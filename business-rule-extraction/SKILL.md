---
name: business-rule-extraction
description: Extract atomic rules from contracts and workflows. Use for business rule extraction in QA reviews.
---

# Extract atomic rules from contracts and workflows

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

Split obligations into actor, trigger, guard, action, exception and scope. Preserve negation, units, time zone and inclusive limits. Keep stable source IDs and distinguish policy from illustrative examples.

## Deliverable

Rule register with source location, normalized statement, exception, dependencies and unresolved terms.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [naodeng/awesome-qa-skills / business-rule-extraction](https://github.com/naodeng/awesome-qa-skills/blob/92467e805b0ba76628aaef6f1c451cb720f78ec0/skills/en/testing-types/business-rule-extraction/SKILL.md). This guide works offline.
