---
name: edge-case-discovery
description: Find rare combinations and operation ordering risks. Use for edge case discovery in QA reviews.
---

# Find rare combinations and operation ordering risks

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

Start from a known successful flow. Vary one boundary, actor, event order or time window at a time. Combine changes only where they interact. Compare with a control and deduplicate by failure mechanism.

## Deliverable

Ranked hypothesis, setup, control, variation, oracle and unresolved assumptions. Label unexecuted ideas as hypotheses.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [naodeng/awesome-qa-skills / edge-case-discovery](https://github.com/naodeng/awesome-qa-skills/blob/92467e805b0ba76628aaef6f1c451cb720f78ec0/skills/en/testing-types/edge-case-discovery/SKILL.md). This guide works offline.
