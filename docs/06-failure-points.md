# 06 — Failure Points

> **What this file is for.** The honest list of fragile spots. The places where the team already knows "if X breaks, Y goes down too." The blast radius of each. This is **not** a list of every theoretical risk — only ones with real precedent or a clear next-incident waiting to happen.

## How to read this list

Each failure point has three parts:

- **What can go wrong** — described in plain language
- **Blast radius** — what else breaks when this fails
- **Why it hasn't been fixed yet** — be honest. Effort vs. likelihood vs. priority.

## Failure points

### FP-001 — `<short title>`

- **What can go wrong**: TODO
- **Blast radius**: TODO
- **Detection**: how do you find out? (alarm, customer report, accidentally)
- **Mitigations in place**: TODO
- **Why not fully fixed**: TODO
- **Runbook**: `07-runbook.md#<anchor>`

### FP-002 — `<short title>`

<!-- TODO: same shape -->

### FP-003 — `<short title>`

<!-- TODO -->

## Recent near-misses

<!-- TODO: things that *almost* caused an incident in the last 1-2 quarters.
     Capture them while memory is fresh. -->

- TODO

## Where to go next

- `07-runbook.md` — what to do when one of these actually fires
