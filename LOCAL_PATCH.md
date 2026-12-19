# Local patch: deferred conversation rewind (last message only)

> This branch is a local/unofficial follow-up to PR #139 (`feat/file-rewind`) and is not part of that PR. The upstream PR keeps `session.revert.files` only.

This branch adds `session.revert.conversation` and `session.revert.both` on top of the file rewind support, for **the last user message only**, by deferring ZCode's `editUserQuery` until Paseo sends the next prompt.

## Behavior

- **Rewind files**: unchanged from PR #139 (immediate `applyFileRewind`, any message).
- **Rewind conversation**: accepted only for the latest real-user message. `session.revert` records a pending target (`entityId`, stored in plugin memory keyed by the native ZCode session ID so it survives Paseo closing/reopening the provider session) and returns `request.completed`. Paseo cuts the timeline and restores the prompt to the composer. When the user sends the next message, the plugin sends `editUserQuery` with the edited text instead of `sendText`, truncating the conversation and starting the new turn in one command.
- **Rewind conversation and files**: applies `applyFileRewind` immediately (skips when the turn has no active file changes), then defers the conversation part the same way; the next message uses `editUserQuery` with `workspaceMode: "preserve"`.
- The next prompt must be a plain message (text/attachments); commands, `/plan` and `/goal` are refused while a rewind is pending, keeping the pending target.

## Known limitations

1. **Last message only.** Only the latest real-user `userInput` row has `actions: { canEdit: true, editDisposition: "rewind" }`; `editUserQuery` on any earlier row is rejected with `guard.actionUnavailable` (verified against the real runtime). Paseo shows the menu on all user messages; clicking conversation/both on an older message returns `REWIND_LAST_MESSAGE_ONLY`, which Paseo treats as an unknown outcome (`RewindOutcomeUnknownError`) and keeps the rewind open until "Reload agent" — the plugin API cannot report `RewindNotAppliedError` from a failed `session.revert` request. File rewind on older messages is unaffected.
2. **Truncation is deferred and violates the `request.completed` contract.** Until the next prompt is sent, ZCode still has the old turn. Before that prompt:
   - "Reload agent" reconciles provider history and appends the still-present turns back (`planProviderHistory`).
   - A daemon/plugin restart loses the in-memory pending target; the next message is sent via `sendText` while Paseo's timeline is already cut, diverging ZCode history from the timeline.
   - Another ZCode client (Desktop/CLI) sending a message makes the target no longer the latest editable input.
3. **No per-turn tool disallowlist on the resent turn.** `editUserQuery`'s payload has no `toolDisallowlist` field and `buildCanonicalIntent` does not inherit it. In the real ZCode 4.0.0 runtime the resent turn's model request re-exposed the hidden Session tools `CreateSession`, `ForkSession`, `SendToSession` and `InterruptSession` (`mcp__node_repl__js` was not observed with the patched runtime).
4. For `both`, if `applyFileRewind` fails (e.g. files changed outside ZCode), `session.revert` fails before setting the pending target; Paseo leaves the conversation rewind open until Reload agent.
5. The resent turn runs the model and tools again, which matches edit-and-resend.

## Verification

- `npm test` (31 files, 343 tests), `npm run typecheck`, `npm run build`, `npm run format:check`.
- Isolated real ZCode 4.0.0-paseo.1 stdio runtime contract (temporary HOME, local fixture model, shared user data not accessed): after `session.revert` (conversation) + provider session close/reopen + edited resend, ZCode rows become `["first message", "edited latest message"]`, the model request contains only the edited message, and no duplicate live user messages are emitted. `both` on a turn without file changes skips file rewind and completes conversation rewind on the next message. An older-message target fails with `REWIND_LAST_MESSAGE_ONLY`.
