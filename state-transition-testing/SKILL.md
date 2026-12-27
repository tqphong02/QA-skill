---
name: state-transition-testing
description: Design tests for allowed and rejected state changes. Use for state transition testing in QA reviews.
---

# Design tests for allowed and rejected state changes

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

Identify initial and terminal states. Map events, guards, side effects and persisted target states. Include denied events, retries and interrupted transitions. Do not infer rejection from absent specification.

## Deliverable

From state, event, guard, target, persisted effect and evidence per transition. List unconfirmed transitions separately.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [naodeng/awesome-qa-skills / state-transition-testing](https://github.com/naodeng/awesome-qa-skills/blob/92467e805b0ba76628aaef6f1c451cb720f78ec0/skills/en/testing-types/state-transition-testing/SKILL.md). This guide works offline.
