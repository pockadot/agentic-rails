# Contributing

Agentic Rails is maintained by Pockadot LLC. Proposals and corrections are welcome from anyone.

## Reporting a problem or proposing a change

Open an issue that names the rail and, when it applies, the requirement ID (for example ASK-12). Describe what is unclear or wrong, and what a host or agent would do differently under your proposal.

## Changing a rail

A pull request that changes a rail updates everything that describes it together: `SPEC.md`, the schema, the examples, the agent instructions and `CHANGELOG.md`. Every example must still validate against the schema.

Versions follow [semantic versioning](https://semver.org):

- **Patch** (1.0.1): wording and clarifications that do not change what a conforming host does.
- **Minor** (1.1.0): additions that existing conforming hosts and agents can ignore, such as an optional field.
- **Major** (2.0.0): anything that would make an existing conforming host or agent stop conforming.

Requirement IDs are never reused. A removed requirement keeps its ID, marked as removed.

## Proposing a new rail

Open an issue with the rail's profile (the ten dimensions in the README) and the interaction it covers. A new rail is added once it has a spec with numbered requirements and a conformance section, a JSON Schema, examples, agent instructions, and at least one implementation or working prototype.

## License of contributions

Contributions are accepted under the Apache License 2.0, the license of this repository, which includes a patent grant from each contributor for what they contribute.

## Decisions

The maintainers decide what is merged and released, and explain the reasoning in the issue or pull request.
