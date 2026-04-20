# Clean Code Java Review Heuristics

Use these heuristics as review prompts, not as automatic findings. Flag an issue only when it creates real maintenance cost, hides behavior, increases bug risk, or conflicts with local conventions.

## Names

- Prefer names that reveal intent, domain meaning, units, and lifecycle.
- Avoid misleading names, overloaded abbreviations, and names that differ only by noise words.
- Prefer pronounceable, searchable names for important concepts.
- Flag generic names like `data`, `obj`, `manager`, `processor`, or `util` when they obscure behavior.

## Functions

- Prefer small functions that operate at one level of abstraction.
- Watch for long methods with unrelated phases: validation, fetching, mutation, formatting, persistence, and notification.
- Flag hidden side effects, output parameters, surprising mutation, and boolean flag parameters that split behavior.
- Prefer extracting named helpers when comments divide a method into sections.

## Comments

- Prefer code that explains itself through names, structure, and tests.
- Keep comments that explain intent, constraints, tradeoffs, protocol quirks, or non-obvious domain rules.
- Flag stale comments, commented-out code, redundant narration, and comments used to excuse confusing code.

## Objects And Data

- Keep domain behavior near the data it protects.
- Avoid exposing mutable internals through getters.
- Avoid train-wreck call chains that reveal too much object structure.
- Prefer clear boundaries between domain objects, DTOs, persistence models, and API contracts.

## Error Handling

- Treat exceptions as part of the contract.
- Prefer specific exceptions and useful context in messages.
- Avoid returning null for exceptional states unless required by existing API contracts.
- Avoid catching `Exception` or `Throwable` unless the code rethrows, wraps with context, or is at a process boundary.

## Classes And Modules

- Prefer high cohesion and narrow responsibilities.
- Watch for classes that mix policy and mechanism, business rules and framework glue, or creation and use.
- Keep public APIs small; prefer package-private visibility when possible.
- Avoid static mutable state and global registries unless the project architecture explicitly relies on them.

## Tests

- Tests should be readable as behavior examples.
- Prefer one concept per test, clear arrange-act-assert flow, and meaningful assertions.
- Avoid tests coupled to incidental implementation details.
- Add regression tests for fixed defects and boundary tests for changed conditionals.

## Suppression Policy

Suppress annotations are a last-resort escape hatch and are disallowed for this skill's target code. Reviewers should ask for the underlying warning to be fixed.

Common alternatives:
- Replace raw types with parameterized types.
- Remove unused code rather than suppressing unused warnings.
- Fix visibility or API shape instead of suppressing deprecation or access warnings.
- Isolate unavoidable legacy interop behind a tiny, well-tested adapter without adding new suppress annotations.
- Prefer type-safe conversion helpers over unchecked casts.
