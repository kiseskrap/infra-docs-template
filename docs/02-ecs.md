# 02 — ECS Topology

> **What this file is for.** Compute layout. ECS clusters, task definitions per service, scaling triggers, the Fargate-vs-EC2 split. Enough that an engineer can understand "where does this service actually run?" without reading Terraform.

## Cluster layout

<!-- TODO: list the clusters and what runs where. The convention matters more
     than the count — readers should understand the *why* of the grouping. -->

| Cluster | Launch type | Purpose | Services |
|---------|-------------|---------|----------|
| `<cluster-a>` | Fargate / EC2 | TODO | TODO |
| `<cluster-b>` | Fargate / EC2 | TODO | TODO |

## Per-service task sizing

<!-- TODO: convention for CPU/memory choices. If you have one. If you don't,
     say so — "ad-hoc per team" is honest and useful. -->

- Default: TODO
- Override pattern: TODO

## Autoscaling

<!-- TODO: how services scale. Target tracking? Step? Scheduled? -->

- **Target metric**: TODO
- **Min / max bounds**: TODO
- **Cooldowns**: TODO

## EC2-backed clusters (if any)

<!-- TODO: if you run any EC2 launch type. Cover capacity providers, AMIs,
     SSM access. If you're pure Fargate, just write "none — Fargate only" -->

TODO

## Where to go next

- `04-deployment.md` — how new task definitions land on these clusters
- `06-failure-points.md` — known compute-side fragile spots
