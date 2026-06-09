# Roadmap

Each unchecked item is a future commit. Sequence is "structure first, then a worked example, then depth."

## v0.2 — worked example: AcmeShop platform

Fill in the seven sections using a fictional e-commerce platform — domains `orders`, `payments`, `catalog`, `shipping` — so adopters can see the framework in action before applying it to their own platform.

- [ ] `docs/00-overview.md` — AcmeShop platform overview (domains, ownership, stage of life)
- [ ] `docs/01-service-architecture.md` — service map (orders / payments / catalog / shipping), inter-service contracts, Aurora and Lambda usage
- [ ] `docs/02-ecs.md` — cluster layout, task sizing conventions, autoscaling triggers
- [ ] `docs/03-queue-event.md` — async paths (SQS for order events, EventBridge for shipping notifications)
- [ ] `docs/04-deployment.md` — env sharding (dev / stage / prod), CodeDeploy blue/green for prod
- [ ] `docs/05-cost.md` — top monthly cost categories, ranked
- [ ] `docs/06-failure-points.md` — known fragile spots (cross-service deadlocks, retry storms)
- [ ] `docs/07-runbook.md` — top five incident patterns with response steps

## v0.3 — depth

- [ ] `examples/acmeshop/` — actual AcmeShop docs as a worked example (separate from the template)
- [ ] `docs/diagrams/` — a small set of editable architecture diagrams (Mermaid, no proprietary tools)
- [ ] Cross-link patterns: "from a service in 01, where does its runbook live?"

## v1.0 — release

- [ ] Polish, tag `v1.0.0`
- [ ] `docs/conventions.md` — write-up of *why* this exact 7-section structure (rejected alternatives, what each section is *not* for)

## Out of scope (intentionally)

- A docs static site generator. Markdown is the source of truth.
- Auto-generation from infrastructure (Terraform state, CloudFormation, etc.) — docs are intentional, not auto-generated.
- Multi-cloud. AWS-shaped.
