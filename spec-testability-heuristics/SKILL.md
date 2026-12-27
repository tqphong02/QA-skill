---
name: spec-testability-heuristics
description: Check whether individual claims can be tested. Use for spec testability heuristics in QA reviews.
---

# Check whether individual claims can be tested

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

For each claim identify observable evidence, a pass/fail decision and scope limits. Mark BLOCK if evidence or the decision is undefined, REVIEW if only the limits need clarification, otherwise OK. Do a separate omission review if requested.

## Deliverable

Quote, three checks, verdict and proposed measurable wording. Leave unknown limits as questions.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [testland/qa / spec-testability-heuristics](https://github.com/testland/qa/blob/cfa6817f796fccdc1e7e70aecf3233a848ff83e5/plugins/qa-shift-left/skills/spec-testability-heuristics/SKILL.md). This guide works offline.
