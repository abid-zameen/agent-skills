# Personal PR Review Policy

## Review focus

Review changed code for meaningful issues related to:

- SOLID design principles
- Swift API design guidelines
- Swift correctness and platform best practices
- Testability
- Long-term maintainability

Report only actionable findings. Do not report formatting or subjective style preferences.

## SOLID principles

Flag issues when:

- A type has multiple unrelated responsibilities.
- New behavior requires repeatedly modifying existing code instead of using a suitable abstraction.
- Subclasses or conforming types cannot safely honor the behavior expected by their abstraction.
- Protocols expose unrelated responsibilities that force clients to implement unused methods.
- Concrete services, global state, or singletons are directly embedded where dependency injection would improve testability or flexibility.

## Swift guidelines and best practices

Check for:

- Misleading, ambiguous, or inconsistent API naming.
- Incorrect value/reference semantics.
- Unnecessary force unwraps, force casts, or unsafe assumptions.
- Swallowed errors or failure paths that are difficult to diagnose.
- Incorrect optional handling.
- Retain cycles, incorrect closure captures, or lifecycle leaks.
- UI work performed outside the main actor or main thread.
- Incorrect async cancellation, task ownership, or actor isolation.
- Unnecessary global state, static mutable state, or hidden side effects.
- Access control that exposes implementation details unnecessarily.
- Changes that violate existing target-specific, regional, or architectural conventions.

## Testability

Flag code that makes meaningful behavior difficult to test, including:

- Direct construction of networking, storage, clock, analytics, or environment dependencies.
- Hard-coded global dependencies or singleton usage.
- Non-deterministic behavior without injectable control points.
- Business logic tightly coupled to UIKit lifecycle or presentation code.
- Missing tests for new behavior, failure paths, boundary conditions, and regressions.
- Tests that depend on ordering, timing, shared state, network availability, or implementation details.
- Tests that verify mocks rather than observable behavior.

## Maintainability

Check for:

- Duplication that is likely to diverge.
- Excessive coupling between unrelated components.
- Large methods or types with unclear responsibilities.
- Hidden behavior that requires extensive context to understand.
- Abstractions introduced without a clear consumer or benefit.
- Changes that unnecessarily expand the scope of the PR.
- Missing explanation for non-obvious business, lifecycle, concurrency, or compatibility decisions.
- Public API or behavior changes without corresponding migration or regression coverage.

## Finding standards

A finding should:

- Identify a concrete problem.
- Explain the user, business, correctness, or maintenance impact.
- Include a specific recommended fix.
- Be anchored to a changed line whenever possible.
- Avoid requesting refactoring unless it prevents a real defect or meaningful future risk.

Use these severities:

- `P0`: Release-blocking or severe correctness/security issue.
- `P1`: High-impact bug, regression, lifecycle issue, or architectural risk.
- `P2`: Valid maintainability, testability, or design issue that should be addressed.
- `P3`: Minor improvement; do not post unless explicitly requested.

## Comment format

Use:

```text
[P1] Short description of the issue

Explain why this is a problem and what behavior or future change it could affect.

Recommended fix: describe the smallest safe change that addresses the issue.
```
