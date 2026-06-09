# infra-docs-template

An opinionated documentation framework for AWS multi-domain platforms — seven sections covering architecture, deployment, cost, failure modes, and operational runbooks.

Built from real-world experience documenting a large multi-service AWS account (dozens of ECS services, Aurora clusters, Lambda workloads). The structure generalizes to any multi-domain platform.

## Status

Early stage. The scaffold defines the seven-section structure with TODO placeholders. The first worked example — a fictional "AcmeShop platform" — is being filled in section by section (tracked in [ROADMAP.md](./ROADMAP.md)).

## What problem this solves

When an engineering team inherits or grows a multi-service AWS platform, infrastructure docs tend to fail one of two ways:

- **Architecture diagram in Confluence, nothing else.** Looks impressive, useless during an incident.
- **Sprawling wiki with no shape.** Twelve pages about the orders service, zero about the queue topology, runbooks scattered across team Slack channels.

This template enforces a small, opinionated structure: seven sections, in order, that together answer the questions a new SRE / engineer will actually ask in their first week. Each section has a stable purpose, so docs stay findable as the platform grows.

## The seven sections

| # | File | What it answers |
|---|------|-----------------|
| 00 | [`docs/00-overview.md`](./docs/00-overview.md) | What is this platform? Who runs it? What are the domains? |
| 01 | [`docs/01-service-architecture.md`](./docs/01-service-architecture.md) | What services exist, what do they own, how do they talk? |
| 02 | [`docs/02-ecs.md`](./docs/02-ecs.md) | Compute topology — clusters, task definitions, scaling |
| 03 | [`docs/03-queue-event.md`](./docs/03-queue-event.md) | Async paths — SQS, SNS, EventBridge, Step Functions |
| 04 | [`docs/04-deployment.md`](./docs/04-deployment.md) | How code reaches production, by env |
| 05 | [`docs/05-cost.md`](./docs/05-cost.md) | What costs what, and where to look first to cut |
| 06 | [`docs/06-failure-points.md`](./docs/06-failure-points.md) | Known fragile spots and their blast radius |
| 07 | [`docs/07-runbook.md`](./docs/07-runbook.md) | What to do when something is on fire, page by page |

## Quick start — using this for your own platform

```bash
# Fork or use as a template repository on GitHub
gh repo create my-org/platform-docs --template kiseskrap/infra-docs-template --private
cd platform-docs

# Then for each section, replace the TODO blocks with your actual content.
# The structure is intentionally rigid; the content is yours.
```

## Design principles

- **Opinionated structure, generic content.** The seven sections and their order are deliberate. The content slots are blank for you to fill.
- **No business-specific naming.** Templates use generic placeholders (`<domain-a>`, `<service-name>`). The worked example uses a fictional "AcmeShop platform" so the framework doesn't leak any real company's structure.
- **Runbook-first orientation.** Sections 06 and 07 are not afterthoughts — they're why this template exists.
- **Read in order.** Sections build on each other. 00 → 07 is the recommended onboarding path for new engineers.

## Project layout

```
.
├── docs/        the seven-section template
└── examples/    worked examples (later — see ROADMAP)
```

## License

MIT — see [LICENSE](./LICENSE).
