# 07 — Runbook

> **What this file is for.** What to do when something is on fire. One runbook per recurring incident pattern. The on-call engineer should be able to ctrl-F the symptom, find the runbook, and act — without paging anyone for a hint.

## How to read a runbook

Each runbook has the same five sections, in this order, so an exhausted on-call doesn't have to think about navigation:

1. **Symptoms** — what the on-call sees first (alarm name, customer report wording)
2. **Verify** — quick checks to confirm the diagnosis before acting
3. **Mitigate** — restore service. May be temporary
4. **Root-cause** — once the bleeding stops, what to investigate
5. **Communicate** — who to tell, when

## Runbooks

### RB-001 — `<symptom or alarm name>`

> **Related**: `06-failure-points.md#fp-XXX` (if applicable)

#### Symptoms
<!-- TODO: what the on-call sees. The exact alarm name, the customer phrasing. -->
TODO

#### Verify
<!-- TODO: 1-3 quick commands or dashboards. Should take <2 minutes. -->
1. TODO
2. TODO

#### Mitigate
<!-- TODO: numbered steps. Explicit. Include the commands.
     "Click the button" is not enough — *which* button, in *which* console. -->
1. TODO
2. TODO

#### Root-cause
<!-- TODO: where to dig once the immediate fire is out. -->
TODO

#### Communicate
<!-- TODO: status page? Slack channel? Stakeholder list? -->
TODO

---

### RB-002 — `<symptom or alarm name>`

<!-- TODO: same shape -->

### RB-003 — `<symptom or alarm name>`

<!-- TODO -->

### RB-004 — `<symptom or alarm name>`

<!-- TODO -->

### RB-005 — `<symptom or alarm name>`

<!-- TODO -->

## Runbook ownership

<!-- TODO: who maintains these? When was each last verified?
     Stale runbooks are worse than no runbooks. -->

| RB | Last verified | Owner |
|----|---------------|-------|
| RB-001 | TODO | TODO |
| RB-002 | TODO | TODO |

## Escalation

<!-- TODO: when the runbook isn't enough — who to call, in what order. -->

1. TODO
2. TODO
