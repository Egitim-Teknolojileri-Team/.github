# Contributing

These rules apply to every repository in this organisation that does not define its own.

## Workflow

1. Pick an item from the sprint backlog and set its status to In progress.
2. For a non-trivial change, write the plan in the issue before writing code: what you will change and why.
3. Create a branch from `main` named `<type>/<short-description>`, for example `feat/slide-diff` or `fix/case-folding`.
4. Commit in small steps. Start each commit message with the requirement ID, or with `spike:`.
5. Add an implementation note for every meaningful change (see below).
6. Open a pull request, fill in the template, and ask another team member to review it.
7. Merge only after approval and green checks, then delete the branch.

## Implementation notes

Every meaningful change adds `docs/implementations/YYYY-MM-DD-<slug>.md` to the repository it changes, from the template `docs/implementations/_TEMPLATE.md`. The note covers:

1. Problem and motivation
2. What changed, file by file
3. Implementation approach, including the contract of each new public function
4. Mathematical or statistical details, if any
5. Design decisions and the alternatives considered
6. Verification steps that anyone can run
7. Related documents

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
