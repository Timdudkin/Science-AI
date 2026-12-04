# Stream registry — template; inactive until ADR-019 accepted
Coordinator main chat; base 48156dacea643f62c48fc13f565f54069ed03d2a; SPEC 9a0c7b99c0e8b523e5349a074a86da977a1b9110.
| Slot | Task | Status | Branch/base/write scope | Rights/roles/resources/exposure | Next |
|---|---|---|---|---|---|
| Reviewer | S02 feasibility | NOT ACTIVATED | TBD | TBD | ADR-019, own Gate 0 |
| Learning | S08 A0 | NOT ACTIVATED | TBD | TBD | ADR-019, own Gate 0, DS-A2 |
Fill actual fields before activation, one writer expected SHA; no protected data in public Git.
## Activation / resource and review queue (template)
Before activation: agreed feasibility scope, rights, allowed paths, owner-approved numeric limits (compute/time/cost, relay count per chosen period), consumption/remaining; missing prerequisites UNKNOWN until verified, never authorize scored/protected/training. Paid budget default 0. Record incident ID/scope/cause/resolution (distinct incidents count); 2 confirmed organizational incidents => stop expansion. Per reviewer queue: model/role, slot, gate, candidate SHA, state QUEUED/SENT/RESOLVED/UNAVAILABLE, dispatch order, cost/relay count; max 1 SENT per shared reviewer, max 1 queued packet per slot/gate; no repeated Claude request while unavailable. At base change record old/new SHA, complete dependency manifest, diff, candidate/integration checks, applicable test evidence, carryover or delta-review.
