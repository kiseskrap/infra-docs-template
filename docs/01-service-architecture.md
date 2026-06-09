# 01 — Service Architecture

> **What this file is for.** The service map. For each service: what it owns, who it talks to, where it stores state. Enough that a new engineer can pick any service from the list and know what touching it might affect.
>
> **Example below**: filled in for the fictional *AcmeShop platform*. The shape (one service per subsection, fixed fields per service) is the part to keep.

## Service map

The platform runs eleven services across four domains. Synchronous calls flow inward (callers → owners); asynchronous events flow outward (owners → consumers).

```mermaid
flowchart LR
  subgraph orders [orders domain]
    OS[orders-service]
    OW[orders-worker]
  end
  subgraph payments [payments domain]
    PS[payments-service]
    PW[payments-webhook-listener]
  end
  subgraph catalog [catalog domain]
    CS[catalog-service]
    CR[catalog-readmodel]
    CI[catalog-indexer]
  end
  subgraph shipping [shipping domain]
    SS[shipping-service]
    SW[shipping-worker]
    SC[shipping-carrier-webhook]
  end

  Storefront[storefront BFF] --> OS
  Storefront --> CR
  OS --> PS
  OS --> CS
  PW --> PS
  OS -. order.placed .-> SW
  SC -. tracking.update .-> SS
  CI --> CR
  PS -. payment.captured .-> Warehouse[data warehouse]
```

The async edges (dotted) all flow through the queue/event topology in `03-queue-event.md` — this diagram intentionally omits queue names so the service relationships stay readable.

## Services

### `orders-service`

- **Domain**: `orders` (see 00-overview)
- **What it owns**: order aggregate (lifecycle from `PENDING` → `CONFIRMED` → `FULFILLED` / `CANCELLED`), pricing rule application at submission, idempotency keys for client retries
- **Synchronous callers**: `storefront BFF`, internal admin tools
- **Synchronous calls out**: `payments-service` (authorize/capture), `catalog-service` (price lookup at submit)
- **Async events emitted**: `order.placed`, `order.cancelled`, `order.fulfilled` — published to EventBridge bus `orders-events` (see 03)
- **Async consumers heard from**: none — `orders-service` is a publisher only on the async side
- **State**: Aurora MySQL cluster `orders-aurora` (Multi-AZ, two readers + one writer)
- **Language / runtime**: Java 21 on Fargate, Spring Boot
- **Repo**: `acmeshop/orders-service`

### `orders-worker`

- **Domain**: `orders`
- **What it owns**: side-effect work spawned from order events (post-confirmation emails, loyalty point grants, fraud review queueing)
- **Synchronous callers**: none — pure consumer
- **Asynchronous consumers**: SQS queue `orders-side-effects`, fanned out from the `orders-events` EventBridge bus
- **State**: stateless; idempotency tracked in DynamoDB table `orders-worker-idempotency`
- **Language / runtime**: Java 21 on Fargate, same image as `orders-service` with a different entry point
- **Repo**: `acmeshop/orders-service` (yes — shared repo, separate deploy)

### `payments-service`

- **Domain**: `payments`
- **What it owns**: payment-method tokenization, authorize / capture / refund flows against the active PSP (Toss Payments in `prod`, sandbox in `dev` / `stage`), idempotency for retry safety
- **Synchronous callers**: `orders-service` (at order submit and order cancel)
- **Synchronous calls out**: PSP REST API (egress through a NAT gateway with a fixed public IP for PSP allowlisting)
- **Async events emitted**: `payment.authorized`, `payment.captured`, `payment.refunded` — to EventBridge bus `payments-events`
- **State**: Aurora PostgreSQL cluster `payments-aurora` (Multi-AZ, separate cluster from orders so compliance scope is bounded)
- **Language / runtime**: Java 21 on Fargate, Spring Boot
- **Repo**: `acmeshop/payments-service`
- **Sensitive**: PCI scope. See `06-failure-points.md#fp-002` for the data-handling constraints.

### `payments-webhook-listener`

- **Domain**: `payments`
- **What it owns**: receiving asynchronous notifications from the PSP (delayed authorizations, async refunds, dispute notifications) and translating them into internal events
- **Synchronous callers**: PSP webhooks (internet ingress, signature-verified)
- **Synchronous calls out**: `payments-service` internal API
- **State**: stateless; DynamoDB table `payments-webhook-dedup` for replay protection
- **Language / runtime**: Lambda (Node 22), API Gateway HTTP API in front
- **Repo**: `acmeshop/payments-service` (shared repo)

### `catalog-service`

- **Domain**: `catalog`
- **What it owns**: source-of-truth product / variant / pricing data, write API for the merchandising backoffice
- **Synchronous callers**: backoffice tools, `orders-service` (price lookup at submit)
- **Async events emitted**: `catalog.product.upserted`, `catalog.price.changed` — to EventBridge bus `catalog-events`
- **State**: Aurora MySQL cluster `catalog-aurora` (Multi-AZ)
- **Language / runtime**: Python 3.12 on Fargate, FastAPI
- **Repo**: `acmeshop/catalog-service`

### `catalog-readmodel`

- **Domain**: `catalog`
- **What it owns**: denormalized read API optimized for the storefront — the read path the website actually hits. Backed by an OpenSearch index for product search + a DynamoDB cache for hot product detail lookups.
- **Synchronous callers**: `storefront BFF` (overwhelming majority of platform traffic)
- **State**: OpenSearch domain `catalog-search`, DynamoDB table `catalog-readmodel-cache`
- **Language / runtime**: Python 3.12 on Fargate, FastAPI
- **Repo**: `acmeshop/catalog-readmodel`

### `catalog-indexer`

- **Domain**: `catalog`
- **What it owns**: consuming `catalog.product.upserted` / `catalog.price.changed` events and keeping the OpenSearch index + DynamoDB cache in sync. Eventually-consistent — readers may see stale data for up to ~30s after a write.
- **Asynchronous consumers**: SQS queue `catalog-indexer`, fed from `catalog-events`
- **State**: stateless
- **Language / runtime**: Python 3.12 on Fargate

### `shipping-service`

- **Domain**: `shipping`
- **What it owns**: shipment aggregate (a shipment for an order), carrier selection, label generation requests, tracking-state machine (`READY` → `IN_TRANSIT` → `DELIVERED` / `FAILED`)
- **Synchronous callers**: `orders-service` (admin tools query shipment status), `shipping-worker`
- **State**: Aurora MySQL cluster `shipping-aurora` (Multi-AZ)
- **Language / runtime**: Java 21 on Fargate, Spring Boot

### `shipping-worker`

- **Domain**: `shipping`
- **What it owns**: consuming `order.placed` and creating the corresponding shipment, then calling the carrier API for label generation. Retries via SQS visibility timeout; eventual deadletter goes to ops review.
- **Asynchronous consumers**: SQS queue `shipping-orders`, fed from the `orders-events` bus
- **State**: stateless

### `shipping-carrier-webhook`

- **Domain**: `shipping`
- **What it owns**: ingest tracking updates from carriers (CJ Logistics, Hanjin, etc.), translate vendor-specific payloads into the platform's `tracking.update` events
- **Synchronous callers**: carrier webhooks (internet ingress)
- **State**: stateless; DynamoDB table `shipping-webhook-dedup`
- **Language / runtime**: Lambda (Node 22), API Gateway HTTP API in front

### `storefront BFF` (boundary service)

- **Domain**: cross-cutting; owned by the Storefront team, not Platform Engineering
- **What it owns**: orchestrating reads across `catalog-readmodel`, `orders-service`, and the CMS for the website and mobile apps
- **Why it's listed here**: it's the largest single consumer of our APIs. Changes to public-facing contracts (especially in `catalog-readmodel` and `orders-service`) require Storefront team review.
- **Repo**: `acmeshop/storefront-bff` (not in this organization's docs — see Storefront team's docs)

## Inter-service contracts

The contracts that matter — versioned APIs and event schemas. Not every endpoint; the load-bearing ones.

| From → To | Contract | Versioned? | Owner |
|-----------|----------|------------|-------|
| `storefront BFF` → `catalog-readmodel` | Product read API (`GET /products`, `GET /products/{id}`, `POST /products/search`) | yes, URL `/v1/`, `/v2/` | catalog team |
| `storefront BFF` → `orders-service` | Order submit + status (`POST /orders`, `GET /orders/{id}`) | yes, URL `/v1/` | orders team |
| `orders-service` → `payments-service` | Authorize / capture / refund (`POST /payments/authorize`, `POST /payments/{id}/capture`) | yes, URL `/v1/` | payments team |
| `orders-service` → `catalog-service` | Price-at-submit lookup (`POST /catalog/quote`) | yes, URL `/v1/` | catalog team |
| `orders-service` → `orders-events` bus | `order.placed`, `order.cancelled`, `order.fulfilled` events | yes, schema versioned via EventBridge schema registry | orders team |
| `payments-service` → `payments-events` bus | `payment.authorized`, `payment.captured`, `payment.refunded` | yes, schema registry | payments team |
| `catalog-service` → `catalog-events` bus | `catalog.product.upserted`, `catalog.price.changed` | yes, schema registry | catalog team |

Contract-breaking changes follow the **deprecate-don't-delete** rule: new versions are added side-by-side; old versions stay live for at least one full release cycle (~30 days) before retirement, with active callers measured via CloudWatch logs metric filters before the old version is removed.

## Shared infrastructure

Things multiple services rely on. When this list grows, that's a signal to re-evaluate ownership.

- **Auth**: Cognito User Pool for end users (storefront BFF only interacts with it); IAM roles for service-to-service (no shared service account).
- **Secrets**: AWS Secrets Manager, namespaced by service (`/acmeshop/<env>/<service>/...`). Rotation cadence in `04-deployment.md`.
- **Observability**: CloudWatch logs + X-Ray traces; dashboards live in CloudWatch under `acmeshop-<service>-overview`. The cross-service trace IDs are propagated via the `X-Trace-Id` header.
- **VPC**: single VPC per env (`vpc-acmeshop-<env>`); two NAT gateways per env for outbound (HA + the PSP allowlist requirement).

## Where to go next

- `02-ecs.md` — how these services actually run
- `03-queue-event.md` — the async edges in the map above
- `06-failure-points.md` — fragile spots in the contract graph
