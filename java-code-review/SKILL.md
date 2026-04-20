---
name: java-code-review
description: Review Java code changes for correctness, maintainability, readability, tests, API design, concurrency, error handling, and Clean Code-style design issues. Use when Codex is asked to review Java files, Java pull requests, Spring/Jakarta/JVM service code, Maven/Gradle changes, or to provide code-review findings. Explicitly enforce the project rule that new or modified Java code must not use @SuppressWarnings or other suppress annotations to silence warnings; prefer fixing the cause.
---

# Java Code Review

## Review Posture

Lead with risks, not praise. Prioritize bugs, behavioral regressions, security problems, data-loss risks, concurrency hazards, broken contracts, missing tests, and maintainability issues that will slow future changes.

For formal reviews, report findings first with file and line references. Keep summary brief and place it after findings. If no issues are found, say so and mention any residual test gaps.

## Workflow

1. Inspect the changed Java files and nearby tests before judging style.
2. Build a quick mental model of the intended behavior, public contracts, data flow, and failure modes.
3. Check high-risk behavior first: nullability, boundaries, exceptions, transactions, authorization, persistence, concurrency, resource lifecycle, and compatibility.
4. Review maintainability through a Clean Code lens: names, function size, side effects, duplication, abstraction boundaries, testability, and comments.
5. Check tests for meaningful assertions, important edge cases, regression coverage, and readability.
6. Provide only actionable findings. Avoid listing preferences unless they affect correctness, future maintenance, or established local conventions.

## Required Rule

Do not add `@SuppressWarnings`, `@Suppress`, `@SuppressFBWarnings`, `@SuppressLint`, or similar suppress annotations in Java code.

When reviewing code, flag newly added or expanded suppress annotations unless there is an explicit project-standard exception already used in the same narrow context. Prefer fixes that remove the warning source, such as improving generic types, deleting dead code, narrowing visibility, replacing deprecated APIs, handling checked conditions, or refactoring the code path.

If a suppression already exists in untouched code, do not demand unrelated cleanup unless the current change expands, depends on, or makes the suppressed warning more dangerous.

## Java Review Checklist

Check correctness:
- Validate null handling, empty collections, optional values, parsing, numeric overflow, timezone/date behavior, locale-sensitive text, and boundary conditions.
- Verify equals/hashCode/compareTo consistency, immutable value semantics, and collection key stability.
- Confirm exceptions are neither swallowed nor over-broadly caught, and that public methods preserve documented behavior.
- Check I/O, streams, locks, thread pools, database sessions, and HTTP clients for lifecycle and cleanup.

Check design:
- Prefer small functions with one reason to change.
- Prefer intention-revealing names over comments that explain confusing code.
- Keep domain logic out of controllers, DTO mappers, configuration, and persistence plumbing unless local architecture says otherwise.
- Avoid boolean flags that make one method do multiple jobs; suggest separate methods or strategy objects when the split is meaningful.
- Prefer dependency injection and explicit collaborators over hidden global state, static mutable state, or hard-coded clocks.

Check Java idioms:
- Use generics precisely; avoid raw types and unchecked casts.
- Prefer immutable objects and defensive copies when exposing collections or arrays.
- Use `Optional` for return values where locally conventional; avoid fields or parameters of `Optional` unless the project already does so.
- Prefer try-with-resources for closeable resources.
- Avoid synchronizing on public objects, boxed values, strings, or interned objects.
- Avoid parallel streams for I/O-bound or shared-mutable-state work unless the performance case is proven.

Check tests:
- Look for tests that would fail before the change and pass after it.
- Prefer focused assertions over broad snapshot-like checks.
- Cover edge cases that match the changed branch conditions.
- Keep test names descriptive and fixtures minimal.

## Clean Code Heuristics

Use Clean Code-inspired judgment without turning the book into rigid doctrine. Load `references/clean-code-java-review.md` when a review is mostly about maintainability, naming, function structure, comments, or object design.

## Output Style

When acting as a reviewer:
- Use concise findings with severity implied by ordering.
- Include exact file and line references whenever possible.
- Explain the failure mode and why a reader should care.
- Suggest the smallest useful fix direction, especially when flagging suppress annotations.
- Do not rewrite large sections unless the user asks for implementation.

When making code changes instead of reviewing:
- Fix the root cause of warnings rather than suppressing them.
- Preserve existing project style and tests.
- Add or update tests when behavior changes or a bug is fixed.
