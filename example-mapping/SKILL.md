---
name: example-mapping
description: Map stories to examples and unanswered questions. Use for example mapping in QA reviews.
---

# Map stories to examples and unanswered questions

Use the requested scope and identify the relevant source version, actor and evidence. Preserve project IDs and the requested output format. Report in Vietnamese unless requested otherwise.

Group each story by rule. Attach concrete inputs and outcomes to each rule, including one contrasting case where possible. Flag orphan examples and rules with no example. Separate sourced examples from proposals.

## Deliverable

Story ID, rule ID, example, expected result, open question. Route unresolved examples to the discussion agenda.

Keep proposed behavior separate from approved rules. Mark unresolved decisions as `review_required`. A design review supplies no execution verdict.

Method reference: [vnovakovits/claude-skills / example-mapping](https://github.com/vnovakovits/claude-skills/blob/ddc64b95b121eda0eaf1c293f06d353dd22b82b6/plugins/engineering-practices/skills/example-mapping/SKILL.md). This guide works offline.
