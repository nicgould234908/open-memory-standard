# Contributing to the Open Memory Standard

Thank you for your interest in OMS. This is an early-stage specification and community input is essential to getting it right.

## How to Contribute

### Feedback on the Spec

The most valuable contribution right now is reading the specification and telling us what's unclear, what's missing, or what wouldn't work in your implementation. Open an issue with:

- The section number you're referencing
- What the spec currently says
- What you think it should say, and why

### Proposing Changes

For changes to the spec itself, open an issue first to discuss the proposal before submitting a pull request. This is a specification, not a codebase — changes have downstream implications for anyone building against it, so we want to talk through the design before committing to it.

Pull requests should:

- Reference an existing issue
- Change only one thing at a time
- Update any affected JSON Schema files in `schema/` and examples in `examples/` to stay consistent with the spec document

### Reporting Schema Issues

If you find an inconsistency between the spec document and the JSON Schema files, or if an example doesn't validate, please open an issue. Include the specific file and the nature of the inconsistency.

### Extension Proposals

If you're implementing OMS and have found a need for a custom `type.kind`, relationship type, or other extension, consider proposing it as a standard addition. Open an issue describing the extension, the use case, and why it should be part of the core vocabulary rather than a provider-specific extension.

## What We're Looking For

For v0.1, the areas where input is most needed:

- **Context boundaries** — Does the scoping model (active contexts + global) work for your use case? What's missing?
- **Retrieval trace** — Is the excluded memories requirement practical? What would make transparency implementable at scale?
- **Portability** — What would break if you tried to import an OMS export into your system?
- **Weight interoperability** — Significance and confidence scores are provider-defined. Is there a path to making them meaningful across providers, or is advisory-only the right call?
- **Federated sync** — We've described the architecture but deferred the protocol. What do you need from a sync spec?

## Code of Conduct

Be constructive. Critique the spec, not each other. This is an open standard — the goal is to build something that works for everyone, not to win arguments.

## Contact

For questions or discussion that don't fit in a GitHub issue, reach out to Nic Gould at [nicgould.substack.com](https://nicgould.substack.com).
