## What this changes

<!-- One or two sentences. -->

## Related issue

<!-- "Closes #42" closes the issue when this is merged. Use "Refs #42" if it should stay open. -->

Closes #

## How it was checked

<!-- The acceptance check you ran and its result. -->

## Definition of Done

- [ ] Builds on the stable Rust toolchain; `cargo fmt --check` and `cargo clippy -- -D warnings` pass
- [ ] Tests for the new behaviour exist and `cargo test` passes
- [ ] Works with outbound network traffic blocked
- [ ] Any new crate is vendored and passes `cargo deny check`
- [ ] The acceptance check in the linked issue passes on sample data
- [ ] Documentation is updated where behaviour changed
- [ ] Public items have rustdoc; tools have a description and schemas
- [ ] No internal documents, data, credentials or network details are included
- [ ] Reviewed and approved by another team member
