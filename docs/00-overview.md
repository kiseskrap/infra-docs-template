# 00 — Platform Overview

> **What this file is for.** The 30-second pitch of the platform. A new engineer should be able to read this section alone and answer: what is this thing, who runs it, what business domains live here, and what state of life is it in?
>
> **Example below**: this section is filled in for a fictional e-commerce platform called *AcmeShop*. Replace the content (not the structure) with your own platform's details.

## Platform name

`AcmeShop platform`

## One-line description

A multi-domain e-commerce backend serving the AcmeShop website and mobile apps, running on AWS (ECS + Aurora + Lambda) in `ap-northeast-2` (Seoul).

## Business domains

The platform is organized into four bounded contexts. Each domain owns its data and its API surface; cross-domain reads happen through service contracts (see `01-service-architecture.md`), not shared databases.

- `orders` — order lifecycle from cart submission through fulfillment handoff. Owns the orders aggregate, applies pricing rules, emits domain events for downstream consumers.
- `payments` — authorization, capture, refund, payment-method tokenization. Talks to external PSPs; everything else talks to *us*.
- `catalog` — products, variants, inventory snapshots, pricing. Read-heavy. The catalog read API is the single highest-traffic surface in the platform.
- `shipping` — carrier integration, label generation, tracking webhooks. Asynchronous by nature; most flows go through SQS.

## Owners

- **Primary**: Platform Engineering team
- **On-call rotation**: PagerDuty schedule `acmeshop-platform-primary` (24/7, follows-the-sun handoff at 09:00 KST / 20:00 UTC)
- **Domain-specific escalation**: each domain's lead engineer is listed in the team directory; check before paging the rotation for domain-specific business logic questions.

## Stage of life

`stable, actively growing` — the platform is past the experimental phase; the four domains above are load-bearing. Scope expansion is happening at the edges (new shipping carriers, new payment methods) rather than in core domain boundaries.

This means:

- Schema changes in `orders` and `payments` need migration runbooks (see `04-deployment.md`).
- Cross-domain refactors require explicit RFC review.
- New services should slot into an existing domain unless there's a strong case for a fifth domain.

## What this platform is *not*

Equally important — sketches the boundary so requests get routed to the right place.

- **Not the customer-facing storefront.** That's a separate Next.js application maintained by the Storefront team; it consumes our APIs.
- **Not the analytics warehouse.** Domain events flow out to the warehouse via EventBridge, but the warehouse and its BI tooling are owned by Data Platform, not us.
- **Not a CMS.** Content (product copy, marketing pages) lives in a separate headless CMS; we only carry product identifiers and pricing.
- **Not the recommendation engine.** Recommendations are computed by a Lambda/SageMaker pipeline owned by the ML team; we expose product IDs back via the catalog API.

## Where to go next

- `01-service-architecture.md` — services, contracts, data flow
- `07-runbook.md` — if you're here because something is broken
