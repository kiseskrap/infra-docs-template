# Changelog

All notable changes to this project will be documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- `docs/01-service-architecture.md`: dotted async edges in the service-map Mermaid diagram failed to render on GitHub because the labels (`order.placed`, `tracking.update`, `payment.captured`) contained `.`, which collides with the `-. label .->` delimiter. Switched to pipe-label syntax (`-.->|label|`) so the dots are treated as literal text.

### Added
- `docs/00-overview.md` and `docs/01-service-architecture.md` filled in with the fictional *AcmeShop platform* worked example. Four domains (`orders`, `payments`, `catalog`, `shipping`), eleven services across ECS + Lambda + Aurora + DynamoDB + OpenSearch, with a Mermaid service map, per-service detail entries, and the inter-service contract table. The remaining five sections (02 – 07) keep their blank-template state for the next iteration.

## [0.1.0]

### Added
- Initial project scaffold (README, LICENSE, ROADMAP, CHANGELOG).
- `docs/` — seven-section template skeleton: `00-overview`, `01-service-architecture`, `02-ecs`, `03-queue-event`, `04-deployment`, `05-cost`, `06-failure-points`, `07-runbook`. Each file carries section headers, prompts, and TODO markers explaining what to write where; content slots are deliberately blank for adopters to fill in.

[Unreleased]: https://github.com/kiseskrap/infra-docs-template/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/kiseskrap/infra-docs-template/releases/tag/v0.1.0
