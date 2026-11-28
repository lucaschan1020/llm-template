# {{PROJECT_NAME}}

{{ONE_LINE_DESCRIPTION}}

## Commands

| Task | Command |
|---|---|
| Install | `{{INSTALL_CMD}}` |
| Run | `{{RUN_CMD}}` |
| Test | `{{TEST_CMD}}` |
| Lint | `{{LINT_CMD}}` |
| Enable git hooks (once per clone) | `git config core.hooksPath .githooks` |

## Rules

- Follow [docs/documentation.md](docs/documentation.md) for every doc you write or edit.
- {{CROSS_CUTTING_RULE}}
- Never put secrets or personal details in docs. Say where they live.
- A change to architecture, design, interfaces or commands is not done until the owning doc is updated in the same commit.
- The pre-commit hook blocks source changes without docs. Use `SKIP_DOCS_CHECK=1` only when no doc describes the change, and say so in your reply.

## Pitfalls

- {{PITFALL}}

## Documentation index

- [docs/documentation.md](docs/documentation.md): how to write and edit docs.
- [docs/{{TOPIC}}.md](docs/{{TOPIC}}.md): {{ONE_LINE_DESCRIPTION}}
