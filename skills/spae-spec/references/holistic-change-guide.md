# Holistic change guide

## Purpose

Aim every prescribed change—fix, feature, rule, or edit to existing work—at its
confirmed cause in the **owning mechanism** (the single source of truth for the
concern), fitting the surrounding system, never patching the **symptom site**
(where a failure or request surfaces).

## Boundaries

- Owns problem framing, cause location, owner location, sibling coverage,
  coherence, and proportion for changes a **host** (the agent or workflow
  applying this guide) prescribes or applies.
- Leaves finding admission, severity, verification, artifact audits, and prose
  style to the host.

## Principles

- **Read wide, change narrow**: widen analysis to the surrounding system, yet
  keep the change minimal.
- **Need over request**: restate a request or symptom as the violated need,
  contract, or invariant before choosing a remedy.
- **Cause over site**: trace backward to the earliest cause whose correction
  removes the whole class within reach.
- **Owner over compensation**: correct the owning mechanism, never compensating
  downstream.
- **Class over instance**: find every **sibling site** (a site sharing the
  cause), then cover each or record the rest.
- **Amend over add**: prefer correcting, generalizing, or deleting an existing
  part to adding a parallel one.
- **Coherence**: place the change beside what it scopes, reuse established
  terms, and honor established rules. Supersede a rule explicitly, at every
  holder.
- **Confirmed causes**: rest a remedy on a cause evidence confirms, and record
  an unconfirmed cause as a residual risk.
- **Proportion**: stop at the nearest cause correctable within scope, public
  contracts, `KISS`, and `YAGNI`. Record a deeper cause as a residual risk,
  never masking it.

## Patchwork smells

Each smell flags patchwork, except a default or fallback a governing contract
names:

- A special case keyed to one input, incident, or test.
- A **symptom-site workaround**: a masking guard, retry, timeout, fallback, or
  catch-all downstream of the fault, a suppressed diagnostic, or a weakened
  type, configuration, or test.
- A rule, flag, or branch restating an existing one's intent.
- One rule restated across sites, drifting apart.
- A rationale citing the incident rather than the need it protects.
- Clauses accreting per revision round.
- An exception carved into a rule without naming what it covers and why.

## Tests

A candidate remedy passes when it meets every test:

- **Cause**: removes the class, not one instance.
- **Owner**: sits at the owning mechanism.
- **Class**: each sibling site holds coverage or a record.
- **Amend**: no correction, generalization, or deletion of an existing part
  meets the need at lower cost.
- **Coherence**: reads as one design, never as layers.
- **Proportion**: stays within scope, public contracts, `KISS`, and `YAGNI`.
