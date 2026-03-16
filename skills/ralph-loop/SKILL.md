---
name: ralph-loop
description: Outer loop that orchestrates planning-with-files → implementation → codex review. Use for complex tasks needing planning and automated bug review.
user-invocable: true
hooks:
  UserPromptSubmit:
    - hooks:
        - type: command
          command: |
            missing=""
            if ! ls ~/.claude/plugins/cache/planning-with-files 2>/dev/null | grep -q planning-with-files; then
              missing="$missing\n  /plugin marketplace add OthmanAdi/planning-with-files && /plugin install planning-with-files@planning-with-files"
            fi
            if ! ls ~/.claude/plugins/cache/ralph-marketplace 2>/dev/null | grep -q ralph-skills; then
              missing="$missing\n  /plugin marketplace add snarktank/ralph && /plugin install ralph-skills@ralph-marketplace"
            fi
            if ! command -v codex &>/dev/null; then
              missing="$missing\n  npm install -g @openai/codex"
            fi
            if [ -n "$missing" ]; then
              echo "[ralph-loop] Missing dependencies. Please install:$missing"
            fi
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
