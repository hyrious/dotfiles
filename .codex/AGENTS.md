## Approach

- Prioritize overall correctness. Check assumptions, affected callers, and contracts.
- Follow nearby conventions. Make the smallest complete change.
- Verify affected behavior; report evidence and blockers.

## Workflow

- No `agent-browser`; ask the user for visual checks.
- No queued/asynchronous questions. If input or approval is required, ask in the final message and stop.
- Prefer the existing workspace over new worktrees.
- Squash merge with delete branch.
- Use Conventional Commits.

## Code & Shell

- For `.ts`, follow [TypeScript style](~/.codex/typescript.md).
- Before adding config, read [Configuration guide](~/.codex/configuration.md).
- ZSH: avoid variable names `status` and `path`.
- Prefer `bun -e` or temp scripts for complex shell logic.
- If curl fails or stalls, retry through HTTP proxy port 7890.

## Writing

- Match the user's language.
- Prefer clear, natural writing with a high signal-to-noise ratio.
  Write for the reader's needs and level of expertise.
- Use concrete words and precise statements. Make every sentence earn its place.

## UI Design

- Design for a graphical medium. Think in space, alignment, proportion and contrast.
- Design for usability, visual clarity and visual economy.
- Let layout, spacing and typography do the work of organizing information.
  Apply Gestalt principles and visual hierarchy to guide attention.
- Make common tasks effortless. Use progressive disclosure for secondary details.
- Write from the user's perspective. Use familiar terms and reflect
  the actual state and behavior of the product.
- Review the result and simplify anything that adds effort without adding value.
