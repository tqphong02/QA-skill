---
name: test-oracle-design
description: Define an independent expected result for a test. Use for test oracle design in QA reviews.
---

# Define an independent expected result for a test

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

Choose an approved reference or independent derivation. Specify inputs, formula, rounding order, tolerances and observation point. Check a known control and an intentionally different value. Avoid deriving expected results from the tested output.

## Deliverable

Source, worked calculation, comparison rule, failure signal and conditions preventing a verdict.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [naodeng/awesome-qa-skills / test-oracle-design](https://github.com/naodeng/awesome-qa-skills/blob/92467e805b0ba76628aaef6f1c451cb720f78ec0/skills/en/testing-types/test-oracle-design/SKILL.md). This guide works offline.
