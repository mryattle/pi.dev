## Subagent orchestration policy

Two subagent orchestration tools are available:

- `subagent`: standard pi-subagents.
- `subagents`: pi-durable-subagents.

### Standard subagents

Prefer `subagent` for:

- Quick codebase exploration.
- Short research and implementation tasks.
- Immediate code reviews.
- Nested subagents.
- Missions and scheduled tasks.
- External CLI agents.

### Durable subagents

Prefer `subagents` for:

- Long-running background tasks.
- Large refactoring and migrations.
- Persistent multi-step workflows.
- Tasks requiring crash recovery.
- Work that must survive parent session termination.
- Long-running parallel implementations.

### Coordination rules

- Use standard subagents by default for short tasks.
- Use durable subagents when persistence or recovery is important.
- Do not submit the same task to both orchestrators.
- Do not allow both orchestrators to modify the same files concurrently.
- Use isolated Git worktrees for concurrent write operations.
- Reuse shared agent definitions.
- Check existing durable runs before starting replacement work.

## Subagent quota exhaustion recovery

When a subagent fails because of provider quota exhaustion, insufficient credits, or usage limits:

- Preserve the original run ID and session files.
- Do not launch a replacement subagent.
- Do not switch to another model or provider without explicit user approval.
- Inform the user that the provider quota has been exhausted.
- Wait for the user to confirm that the quota is available again.
- Resume the original failed subagent using its run ID and persisted session.
- Preserve the original model, thinking level, context, and worktree.
- Continue from the existing progress instead of restarting the task.
- Inspect failed runs associated with the current parent session before launching new work.
