# Architecture Review Board (ARB)

## Purpose

The Architecture Review Board exists to ensure significant technical decisions
are made deliberately, communicated clearly, and consistent with the
organization's overall technical direction. It is a review function, not a
approval bottleneck: the goal is better decisions and shared context, not
slowing teams down.

## Scope

Bring a proposal to the ARB when a change:

- Introduces a new service, system, or major dependency
- Changes a shared API, data model, or data contract used by other teams
- Affects security, privacy, compliance, or data retention posture
- Has significant cost, scaling, or operational impact
- Reverses or significantly deviates from a prior architectural decision

Day-to-day implementation choices, internal refactors, and single-team
decisions with no cross-team impact do **not** need ARB review.

## Membership

| Role | Responsibility |
|---|---|
| Chair | Runs meetings, keeps the decision log up to date, breaks ties |
| Core members | Standing reviewers representing major engineering areas (e.g. platform, security, data, infra) |
| Proposer | The engineer(s) presenting the proposal; attends their own review |
| Guests | Subject-matter experts invited for a specific proposal |

Core membership should be small enough to move fast (aim for 4-6 people) and
rotate periodically so it doesn't become a permanent gatekeeper role.

## Process

1. **Draft** — Proposer writes up the proposal using the
   [proposal template](templates/proposal-template.md) and shares it async
   for comments at least 2 business days before review.
2. **Triage** — Chair confirms the proposal is in scope and schedules it,
   or redirects it if it doesn't need a full review.
3. **Review** — Async comments are addressed first; a live session is only
   needed if there's unresolved disagreement or the proposal is high-risk.
4. **Decision** — One of:
   - **Approved** — proceed as proposed
   - **Approved with conditions** — proceed, with specific follow-ups required
   - **Needs revision** — proposer updates and resubmits
   - **Rejected** — with documented rationale
5. **Record** — Chair (or proposer) files the outcome using the
   [decision record template](templates/decision-record-template.md) in
   `docs/architecture-review-board/decisions/`. This log is the source of
   truth for "why did we decide this."

## Cadence

- Standing review slot: weekly, 30-60 minutes, agenda published 1 business
  day in advance.
- Async review (comment threads on the proposal doc) is the default; live
  meetings are for resolving disagreement, not rubber-stamping.
- Urgent proposals can request an out-of-cycle review from the Chair.

## Escalation

If the proposer disagrees with a decision, they can request a re-review with
new information, or escalate to engineering leadership if a decision
materially blocks a business-critical timeline.

## Decision Log

All decisions are recorded under `docs/architecture-review-board/decisions/`,
one file per decision, named `NNNN-short-title.md` (zero-padded, sequential).
