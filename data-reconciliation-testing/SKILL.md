---
name: data-reconciliation-testing
description: Reconcile totals and records across views or datasets. Use for data reconciliation testing in QA reviews.
---

# Reconcile totals and records across views or datasets

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

Align keys, scope, cutoffs, time zones, filters, null handling, precision and deduplication. Compare keys and multiplicities before aggregates. Recompute totals independently and isolate offsets hidden by matching totals.

## Deliverable

Population counts, missing or extra keys, per-key deltas, aggregate delta and approved tolerance. Mask sensitive identifiers.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [naodeng/awesome-qa-skills / data-reconciliation-testing](https://github.com/naodeng/awesome-qa-skills/blob/92467e805b0ba76628aaef6f1c451cb720f78ec0/skills/en/testing-types/data-reconciliation-testing/SKILL.md). This guide works offline.
