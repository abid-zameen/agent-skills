---
name: personal-pr-review
description: Review a manually provided GitHub pull request using the user's personal SOLID, Swift, testability, and maintainability principles. Use when the user provides a PR URL or number and asks for a review, draft findings, or approved comments. Never modify code or post review comments until the user explicitly approves selected finding IDs.
---

# Personal PR Review

Review only the pull request supplied by the user. Produce a draft first, then publish only the findings the user explicitly approves.

## Workflow

1. Resolve the repository, pull request number, base commit, head commit, title, and changed files from the supplied PR URL or number.
2. Read the applicable repository `AGENTS.md` files and `references/review-policy.md`. Apply repository-specific rules together with the personal policy; repository-specific behavior takes precedence when the rules are more specific.
3. Inspect the complete PR diff and relevant surrounding code. Follow important call sites, protocols, resources, target membership, and tests when the diff alone is insufficient.
4. Check test coverage and testability of changed behavior. Do not change code, tests, branches, or repository files.
5. Produce a draft review with numbered finding IDs such as `F1`, `F2`, and `F3`.
6. Each finding must include severity, file and line when possible, the concrete problem, impact, and smallest recommended fix.
7. Report only actionable findings. Do not report formatting or subjective style preferences.
8. Stop after presenting the draft. Do not post comments, request changes, approve the PR, or resolve threads until the user gives an explicit publishing instruction.

## Approval gate

Treat only explicit instructions as approval, for example:

- `Publish F1 and F3`
- `Publish all P1 findings`
- `Publish all findings`
- `Do not publish anything`

If the instruction is ambiguous, ask which finding IDs to publish. Never interpret general agreement, thanks, or a request for a summary as permission to post.

Before publishing, show the exact selected comments and whether each will be an inline or top-level comment. Re-check that the PR head commit is unchanged since the draft was created. If it changed, regenerate the review draft.

## Publishing

After explicit approval, use the connected GitHub capability or authenticated `gh api` to submit one pull-request review containing only the approved findings. Prefer inline comments anchored to changed lines. Use a top-level review comment only when a finding cannot be anchored to a changed line.

Do not modify the PR description, labels, assignees, branch, code, or review-thread resolution unless the user separately requests it. Do not submit `APPROVE` or `REQUEST_CHANGES` unless the user explicitly asks for that event; the default is `COMMENT`.

## Output format

Start with a short summary, then list findings in this format:

```text
F1 — P1 — Sources/Example.swift:42
Title: Short, specific issue
Problem: What is wrong and why it matters.
Impact: User, correctness, lifecycle, testability, or maintenance consequence.
Recommended fix: Smallest safe change.
```

If a structured artifact is requested, conform to `review-schema.json`.

If there are no actionable findings, say so clearly and mention any review limitations.
