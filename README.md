# Personal Agent Skills

Portable personal skills for coding agents. The canonical skill packages live under `skills/` and are designed to work across Codex, Claude Code, and Gemini CLI.

## Available skills

### `personal-pr-review`

Review a manually provided GitHub pull request using personal SOLID, Swift, testability, and maintainability principles.

The workflow is intentionally human-gated:

1. Provide a PR URL or number.
2. Generate a numbered draft review.
3. Inspect and approve selected finding IDs.
4. Publish only the approved comments.

The skill must not modify code or post review comments during the draft phase.

## Installation

Copy `skills/personal-pr-review` into the personal skills directory for the agent you want to use:

- Codex: `~/.codex/skills/personal-pr-review`
- Claude Code: `~/.claude/skills/personal-pr-review`
- Gemini CLI: `~/.gemini/skills/personal-pr-review`

The `agents/openai.yaml` file is Codex UI metadata. Claude Code and Gemini CLI can ignore it.

## Usage

Start a review with a prompt such as:

```text
Review this PR:
https://github.com/owner/repository/pull/123
```

After reviewing the draft, approve specific findings explicitly:

```text
Publish F1 and F3
```

Do not provide GitHub tokens in prompts. Use the agent's authenticated GitHub connector or `gh` session for publishing.
