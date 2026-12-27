---
name: business-state-consistency-testing
description: Check invariants across concurrent business state changes. Use for business state consistency testing in QA reviews.
---

# Check invariants across concurrent business state changes

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

Name a sourced invariant and its scope. Capture comparable snapshots before and after each transition. Compare opposite event orders, retries and reloaded values. Respect the documented convergence interval.

## Deliverable

Entity key, event order, expected invariant, observed snapshots, mismatch and recovery evidence.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [naodeng/awesome-qa-skills / business-state-consistency-testing](https://github.com/naodeng/awesome-qa-skills/blob/92467e805b0ba76628aaef6f1c451cb720f78ec0/skills/en/testing-types/business-state-consistency-testing/SKILL.md). This guide works offline.
