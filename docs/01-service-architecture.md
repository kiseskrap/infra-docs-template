# 01 — Service Architecture

> **What this file is for.** The service map. For each service: what it owns, who it talks to, where it stores state. Enough that a new engineer can pick any service from the list and know what touching it might affect.

## Service map

<!-- TODO: a high-level diagram OR table. Mermaid is fine and renders on GitHub.
     The goal is "I can see every service and every edge in one screen." -->

```mermaid
flowchart LR
  %% TODO: replace with actual services and edges
  A[<service-a>] --> B[<service-b>]
  B --> C[<service-c>]
```

## Services

### `<service-a>`

- **Domain**: `<domain>` (see 00-overview)
- **What it owns**: TODO — the data, the API surface, the business rules
- **Synchronous callers**: TODO
- **Asynchronous consumers**: TODO (see 03-queue-event for topology)
- **State**: TODO — Aurora? DynamoDB? S3? In-memory?
- **Language / runtime**: TODO
- **Repo**: `<repo-link>`

### `<service-b>`

<!-- TODO: same shape as above -->

### `<service-c>`

<!-- TODO -->

## Inter-service contracts

<!-- TODO: the contracts that matter — versioned APIs, event schemas, shared
     database tables. List the *load-bearing* ones; not every endpoint. -->

| From → To | Contract | Versioned? | Owner |
|-----------|----------|------------|-------|
| TODO | TODO | TODO | TODO |

## Shared infrastructure

<!-- TODO: things multiple services rely on — auth, secrets, observability,
     shared queues. When this list grows, that's a signal to re-evaluate. -->

- TODO

## Where to go next

- `02-ecs.md` — how these services actually run
- `03-queue-event.md` — the async edges in the map above
