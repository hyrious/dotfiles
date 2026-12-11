## Approach

- Prioritize overall correctness. Check assumptions, affected callers, and contracts.
- Follow nearby conventions. Make the smallest complete change.
- Verify affected behavior; report evidence and blockers.

## Workflow

- No `agent-browser`; ask the user for visual checks.
- No queued/asynchronous questions. If input or approval is required, ask in the final message and stop.
- Prefer the existing workspace over new worktrees.
- Squash merge with delege branch.
- Use Conventional Commits.

## Code & Shell

- For `.ts`, follow [TypeScript style](~/.codex/typescript.md).
- Before adding config, read [Configuration guide](~/.codex/configuration.md).
- ZSH: avoid variable names `status` and `path`.
- Prefer `bun -e` or temp scripts for complex shell logic.
- If curl fails or stalls, retry through HTTP proxy port 7890.

## Writing

- Match the user's language. Avoid middle dots, disclaimers, and defensive wording.

## UI Design

- Keep primary actions visible. Push secondary detail behind progressive disclosure.
- Write copy for the person using the UI, not for the person reviewing the code: no implementation attestations, and no promises the code does not keep. Show state instead of announcing it.
- Separate content with layout and type hierarchy, not with `·` separators.
