---
name: ralph-loop
description: Outer loop that orchestrates planning-with-files → implementation → codex review. Use for complex tasks needing planning and automated bug review.
user-invocable: true
---

# Ralph Loop

## Workflow

1. **Plan** — invoke `/planning-with-files:plan` for the task

2. **Execute** — follow task_plan.md phases until planning-with-files reports `ALL PHASES COMPLETE`

3. **Review** — run codex:
   ```bash
   codex --model gpt-5.3-codex \
     -c 'model_reasoning_effort="high"' \
     --full-auto \
     "Read task_plan.md. Review all changed files. Find and fix bugs."
   ```

4. **Loop** — if codex made changes, add a review phase to task_plan.md and go back to step 2. Max 3 review loops.

## Rules
- Never skip `/planning-with-files:plan`
- Never skip codex review
- Use `/ralph-skills:ralph` to convert PRDs to prd.json if input is a PRD
