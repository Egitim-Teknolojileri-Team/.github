# Contributing

These rules apply to every repository in this organisation that does not define its own.

## Workflow

1. Pick an item from the sprint backlog and set its status to In progress.
2. Create a branch from `main` named `<type>/<short-description>`, for example `feat/slide-diff` or `fix/case-folding`.
3. Commit in small steps. Start each commit message with the requirement ID, or with `spike:`.
4. Open a pull request, fill in the template, and ask another team member to review it.
5. Merge only after approval and green checks, then delete the branch.

## Checks before you open a pull request

- `cargo fmt --check`
- `cargo clippy -- -D warnings`
- `cargo test`
- `cargo deny check`, when dependencies changed

## Rules

- `main` always builds.
- No direct pushes to `main`.
- A new dependency needs an approved licence and is vendored for offline builds.
- Never commit internal documents, data, credentials or network details. See SECURITY.md.
- A requirement change goes through the specification first, then the code.
