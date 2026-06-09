# 03 — Queue and Event Topology

> **What this file is for.** Every async path in the platform: SQS queues, SNS topics, EventBridge buses and rules, Step Functions. The questions this section should answer: "if I publish to topic X, who hears it?" and "where do failures end up?"

## Topology

<!-- TODO: diagram or table showing producers → topic/queue → consumers.
     Include DLQs and retry behavior. -->

```mermaid
flowchart LR
  %% TODO: replace with real async edges
  P1[<producer>] --> T1[<topic-or-queue>]
  T1 --> C1[<consumer-a>]
  T1 --> C2[<consumer-b>]
  C1 --> DLQ1[<dlq>]
```

## Queues / topics / buses

### `<queue-or-topic-name>`

- **Type**: SQS / SNS / EventBridge bus / Kinesis stream
- **Producer(s)**: TODO
- **Consumer(s)**: TODO
- **Message schema**: TODO (link or inline)
- **Retention**: TODO
- **DLQ**: `<dlq-name>` — checked by `<team or alarm>`
- **Replay strategy**: TODO

### `<queue-or-topic-name>`

<!-- TODO: same shape -->

## Retry and failure handling

<!-- TODO: the convention(s). If retries are per-service, say so. If there's
     a platform-wide policy (e.g. "DLQs are alarmed by SRE within 1h"), state
     it here exactly once. -->

TODO

## Step Functions (if any)

<!-- TODO: orchestrations. Each one is a sub-section. -->

TODO

## Where to go next

- `06-failure-points.md` — fragile async paths and their blast radius
- `07-runbook.md` — what to do when a DLQ fills up
