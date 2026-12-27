---
name: decision-table-testing
description: Design decision tables for interacting business rules. Use for decision table testing in QA reviews.
---

# Design decision tables for interacting business rules

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

Enumerate condition domains including absent values. Partition ranges without overlap. List feasible combinations before merging equivalent rows. Justify impossible rows and use a wildcard only if the outcome is independent of that condition.

## Deliverable

Rule ID, conditions, action, source and example per distinct outcome. Flag conflicting or undefined rows.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [naodeng/awesome-qa-skills / decision-table-testing](https://github.com/naodeng/awesome-qa-skills/blob/92467e805b0ba76628aaef6f1c451cb720f78ec0/skills/en/testing-types/decision-table-testing/SKILL.md). This guide works offline.
