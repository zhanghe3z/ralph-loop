# autorun

A Claude Code skill that orchestrates an autonomous development loop:

**planning-with-files → implementation → codex review**

## Install

```
# 1. planning-with-files
/plugin marketplace add OthmanAdi/planning-with-files
/plugin install planning-with-files@planning-with-files

# 2. ralph-skills
/plugin marketplace add snarktank/ralph
/plugin install ralph-skills@ralph-marketplace

# 3. codex CLI
npm install -g @openai/codex

# 4. autorun
/plugin marketplace add zhanghe3z/autorun
/plugin install run@autorun
```

## Usage

```
/autorun:run
```

## Dependencies

- [planning-with-files](https://github.com/OthmanAdi/planning-with-files)
- [ralph-skills](https://github.com/snarktank/ralph)
- `codex` CLI: `npm install -g @openai/codex`

## How it works

1. Invokes `/planning-with-files:plan` to create `task_plan.md` and manage context
2. Executes phases until planning-with-files reports `ALL PHASES COMPLETE`
3. Runs codex with `gpt-5.3-codex` at `high` reasoning effort to review and fix bugs
