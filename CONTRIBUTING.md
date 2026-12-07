# Contributing

These rules apply to every repository in this organisation that does not define its own.

## Workflow

1. Every piece of work has an issue. If there is none, open one with the matching template: Bug, Feature, Spike or Task.
2. Pick an item from the sprint backlog and set its status to In progress.
3. Create a branch from `main` named `<type>/<short-description>`, for example `feat/slide-diff` or `fix/case-folding`. Types: `feat`, `fix`, `spike`, `docs`, `chore`.
4. Commit in small steps. Start each commit message with the issue number, for example `#42: add slide diff`. If the work delivers a written requirement, add its ID in the message as well.
5. Open a pull request, fill in the template, link the issue with `Closes #42`, and ask another team member to review it.
6. Merge only after approval and green checks, then delete the branch.

## Checks before you open a pull request

Run the same checks your repository's CI runs. For Rust repositories:

- `cargo fmt --check`
- `cargo clippy -- -D warnings`
- `cargo test`
- `cargo deny check`, when dependencies changed

## Rules

- `main` always builds.
- No direct pushes to `main`.
- A new dependency needs an approved licence and is vendored for offline builds.
- Never commit internal documents, data, credentials or network details. See SECURITY.md.
- Agree a change of scope in its issue before changing the code. If the change affects a written requirement, update that document too.
