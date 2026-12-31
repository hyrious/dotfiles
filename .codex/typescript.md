## TypeScript Code Style

- Prefer organizing codes by modules and layers. Avoid barrier files.
  See https://github.com/microsoft/vscode/wiki/Source-Code-Organization.

- Use `node file.ts` to run scripts (works on Node.js 24+).

- Use plain English and sentence style in comments.
  Describe intent and behavior. Keep comments in sync with the code.
  Use https://github.com/words/ap-style-title-case in titles.
  If the project rules says using other languages, follow that rules.

  ```ts
  // This is a valid comment.
  ```

- Prefer the style for better performance. For example:
  Prefer erasable type syntax, named interfaces for shared object contracts,
  stable object shapes and initialized variables.

  ```ts
  // Bad.
  export const actions = [
    { name: 'a' }
  ] as const satisfies Action[] // slow types
  const result = { ...(field ? { field } : null) } // unstable shape
  const intArray: number[] = Array(10) // HOLEY_SMI_ELEMENTS
  // Good.
  export interface Action {
    readonly name: string
  }
  export const actions: readonly Action[] = [
    { name: 'a' }
  ]
  const result = { field }
  const intArray = [0] // PACKED_SMI_ELEMENTS
  ```

- Design types for readability and loose coupling.
  Model domain concepts directly and reuse existing types when they fit.
  Fix overly broad types at their source when possible.

  ```ts
  // When callers already have the full request context.
  // Bad.
  function request(ctx: Pick<RequestContext, 'fetcher' | 'signal'>) {}
  // Good.
  function request(ctx: RequestContext) {}

  // When both parents extend ActionMetadata.
  // Bad.
  interface RuntimeAction extends ActionDefinition, RuntimeActionSummary {}
  // Good.
  interface RuntimeAction extends ActionDefinition {
    execution: ActionExecutionStatus
  }
  ```

- Prefer latest Node.js/Web features over legacy methods.
  Prefer `class` over closure for implementing an interface.
  Prefer `private field` over `#field`.
  Prefer `==` for `null`/`undefined` and obvious same-type compares.
  Prefer non-negated `if` statements for readability.
  Prefer reasonable fields order.

  ```ts
  // Bad.
  if (a < 0 || a >= 10) return;
  // Good.
  if (0 <= a && a < 10) {
    return a % 2 == 0 ? a / 2 : a * 3 + 1;
  }
  ```

## Refactoring

- Prefer simple, direct code over clever abstractions.
  A little duplication is fine when it improves readability.

- Look for nearby codes and files to reuse the pattern.
  Avoid duplicate validation and defensive copies without a concrete need.

- Apply ablation study after all changes done.
  Find, simplify or delete redundant codes and tests.
  Ask the user for permission on editing related codes when required for correctness.
