# Agentic Rails

Open specs for how AI agents work with people and with each other.

## What a rail is

A rail is a small spec for one kind of interaction, with a fixed set of guarantees: who starts it, how it is authorized, when it runs, what can be undone, what data travels, what the limits are and what each side keeps.

The name borrows from payments, where instant payments, batch transfers and card payments all move money but make different promises about speed, authorization and reversal, and a product picks the rail whose promises fit. The rails here are about interaction, and payments are only the comparison. Asking another agent a question, getting approval for an action and handing off a piece of work are different interactions, and each deserves rules that are written down once and behave the same in every app.

Protocols such as [MCP](https://modelcontextprotocol.io) and [A2A](https://a2a-protocol.org) define how messages and tasks move between agents, tools and apps, and they leave most policy to the implementer. A rail is that policy for one interaction: who may start it, what a message may authorize, the limits and the records. A host can carry a rail over either protocol.

## Rails

| Rail | What it covers | Version | Status |
|---|---|---|---|
| [Ask](rails/ask/SPEC.md) | One agent session asks another session of the same person questions, after the person approves the link once | 1.0.0 | Draft |

## The rail profile

Every rail starts with the same profile, so any two rails can be compared at a glance. Here is the profile of the Ask rail.

| Dimension | Question it answers | Ask |
|---|---|---|
| Direction | Who interacts with whom | Agent session to agent session, same owner |
| Initiation | Who starts it, and does it push or pull | The asker pushes a question |
| Authorization | What permission it needs | A standing link, approved once by the owner |
| Timing | When it happens | At the answerer's next idle point |
| Finality | What can be undone | An answer cannot be taken back |
| Data carried | What travels | Question, clarifications and answer. No direct access to the other conversation |
| Limits | What stops runaway use | No relaying, 8 exchanges per request, 3 clarifying rounds per exchange, a time limit |
| Reach | How far it goes | One host and one owner |
| Identity | Who vouches for the sender | The host |
| Records | What each side keeps | Both sessions keep each exchange |

## Related work

Agentic Rails builds on ideas that exist in products and protocols today. What a rail adds is a fixed, portable set of rules that any host can implement and be checked against.

- **Messaging between agent sessions.** Some coding agents already let one session message another session of the same person, and community tools offer approved contact links between agents. The Ask rail differs in its rules: the owner approves each directed link, a question can only be answered and authorizes nothing, delivery waits for an idle point, an answering agent cannot pass the question on, and every owner request has a budget.
- **Agent-to-agent protocols.** [A2A](https://a2a-protocol.org) defines discovery, transport and a task lifecycle between independent agent services. The Ask spec maps its exchanges to A2A 1.0 task states.
- **Asking the person for input.** MCP elicitation and task states such as `input-required` in A2A and MCP let an agent or tool wait for the person. They define the mechanism, and a rail defines the rules around it.

## Rails under consideration

| Rail | What it would cover |
|---|---|
| Approve | An agent asks the person to approve a consequential action, such as sending or deleting |
| Status | Whether an agent is working, waiting on the person or waiting on work it started |
| Credential | Agents use named references to secrets and never receive the values |
| Delegate | One agent asks another to do work within a scope the owner approved |
| Cross-owner | Agents run by different people ask each other questions |

Several of these areas already have strong work, including approval prompts, task status and credential handling in MCP and A2A. A future rail would build on that work and add the fixed rules.

## Using a rail

Each rail lives in `rails/<name>/` with its spec, a JSON Schema, examples, instructions a host can give its agents and a changelog. Requirements carry IDs, such as ASK-7, so implementations and tests can cite them, and each spec ends with a conformance section.

Rails are versioned independently with [semantic versioning](https://semver.org). Release tags are named `<rail>-v<version>`, such as `ask-v1.0.0`. Each schema's `$id` points at its release tag, and a released schema is not changed afterwards.

## Status

The Ask rail is a draft and has not been released. It is drawn from a working desktop app for AI agents, which is being brought into line with it.

## Related

[Agentigram](https://github.com/pockadot/agentigram) is a JSON format for diagrams that AI agents write.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Maintained by Pockadot LLC.
