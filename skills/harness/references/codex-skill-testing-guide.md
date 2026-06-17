# Codex Harness Validation Guide

Use this guide before claiming a harness is ready.

## Structural Checks

- `AGENTS.md` exists and contains a concise pointer plus change history.
- `.agents/skills/<name>/SKILL.md` exists for every generated skill.
- Skill frontmatter has `name` and `description`.
- Skill body includes enough workflow detail to run without hidden assumptions.
- Optional `.agents/agents/<AgentName>.md` files have role frontmatter and reusable instructions.
- Orchestrator skill references real agent and skill names.
- `_workspace/` exists or is created by the workflow.
- No Claude-only files or commands are generated.

## Trigger Tests

For each skill, write:

- 5 should-trigger prompts.
- 5 should-not-trigger near-miss prompts.

Near-miss prompts should be realistic boundary cases, not obviously unrelated tasks.

Example:

```text
Should trigger: "이번 주 공개자료 리포트 다시 만들어줘."
Should not trigger: "이 문장 하나만 자연스럽게 고쳐줘."
```

## Dry-Run Tests

Document at least one realistic prompt for the orchestrator.

Check:

- Does the workflow choose the right agents and skills?
- Are intermediate artifacts written to `_workspace/`?
- Does the review step have concrete criteria?
- Is the final output path clear?
- Is the failure path described?

## With-Skill vs Baseline

For important skills, compare:

1. Baseline: same task without the skill.
2. With-skill: task using the skill.

Evaluate on task-specific criteria such as:

- completeness
- citation/source preservation
- test coverage
- safety
- repeatability
- output structure

Feed generalizable failures back into the skill. Avoid overfitting to one example.

## Maintenance Audit

Run this when the user asks for harness status, audit, repair, or synchronization.

1. List `AGENTS.md` harness pointers.
2. List `.agents/agents/`.
3. List `.agents/skills/`.
4. Compare pointers against real files.
5. Identify duplicates, stale references, missing orchestrator links, and unused skills.
6. Patch only the drift unless the user asks for redesign.
