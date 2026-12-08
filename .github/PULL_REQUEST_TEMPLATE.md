## What this changes

<!-- One or two sentences. -->

## Requirement

<!-- Requirement ID(s) this delivers, for example FR-XXX-101, or "spike". -->

## How it was checked

<!-- The acceptance check you ran and its result. -->

## Definition of Done

- [ ] Builds on the stable Rust toolchain; `cargo fmt --check` and `cargo clippy -- -D warnings` pass
- [ ] Tests for the new behaviour exist and `cargo test` passes
- [ ] Works with outbound network traffic blocked
- [ ] Any new crate is vendored and passes `cargo deny check`
- [ ] The acceptance check in the specification passes on sample data
- [ ] The specification is updated where behaviour differs from it
- [ ] An implementation note is added under `docs/implementations/`
- [ ] Public items have rustdoc; tools have a description and schemas
- [ ] No internal documents, data, credentials or network details are included
- [ ] Reviewed and approved by another team member
