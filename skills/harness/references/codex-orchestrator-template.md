# Codex Orchestrator Skill Templates

Use these templates when generating `.agents/skills/<domain>-orchestrator/SKILL.md`.

## Template A: Main-Agent Orchestrator

Use for small or sequential workflows.

```markdown
---
name: {domain}-orchestrator
description: "Coordinates {domain} work in Codex. Use for {initial triggers}; also use for rerun, update, improve, revise, partial rerun, or continuing from previous _workspace results."
---

# {Domain} Orchestrator

## When to use this skill

Use when the user asks for {domain workflow}.

## Instructions

- Use only Codex-native tools and OpenAI service surfaces.
- Keep intermediate artifacts in `_workspace/`.
- Preserve user changes.
- Verify before final claims.

## Agent and Skill Roster

| Role | Definition | Skill | Output |
| --- | --- | --- | --- |
| {role} | `.agents/agents/{role}.md` | `{skill}` | `_workspace/{artifact}.md` |

## Workflow

### Phase 0: Context Check

1. Check whether `_workspace/` has previous outputs.
2. If the user asks for a partial rerun, reuse relevant files.
3. If the user provides a fresh input, preserve old notes when useful and start a new run.

### Phase 1: Prepare

1. Read the user request and project guidance.
2. Create `_workspace/` if missing.
3. Record inputs or assumptions in `_workspace/00_input.md`.

### Phase 2: Execute

Run the workflow steps in order. Use the relevant role files and skills as guidance.

### Phase 3: Review

Apply the reviewer checklist. If the review fails, revise once and report remaining concerns.

### Phase 4: Deliver

Write final artifacts, preserve intermediate notes, and summarize validation evidence.

## Error Handling

| Situation | Response |
| --- | --- |
| Missing input | Ask one concise question or proceed with an explicit assumption if safe. |
| Tool unavailable | Use a file-level or manual fallback and report the limitation. |
| Conflicting evidence | Preserve both claims with source notes. |
| Validation failed | Fix once if feasible; otherwise report the blocker. |

## Test Scenarios

- Normal: user provides {input}; orchestrator creates {output}.
- Partial rerun: user asks to improve only {section}; orchestrator reuses `_workspace/`.
- Error: source or test unavailable; orchestrator reports fallback and residual risk.
```

## Template B: Subagent-Orchestrated Workflow

Use only when subagent tools are available and delegation is authorized by the user or session rules.

```markdown
---
name: {domain}-orchestrator
description: "Coordinates {domain} work with Codex subagents when delegation is requested or useful. Use for {triggers}, rerun, update, improve, revise, and partial rerun."
---

# {Domain} Orchestrator

## When to use this skill

Use when {domain workflow} requires independent exploration, parallel review, or disjoint implementation slices.

## Instructions

- Spawn subagents only for concrete, bounded, independent tasks.
- Assign ownership of files or responsibilities.
- Tell subagents they are not alone in the codebase and must not revert others' work.
- Keep final integration in the main thread.
- Use `_workspace/` for intermediate artifacts.

## Agent Roster

| Agent | Purpose | Input | Output |
| --- | --- | --- | --- |
| {agent-1} | {purpose} | {input} | {output} |
| {agent-2} | {purpose} | {input} | {output} |

## Workflow

1. Context check: inspect `_workspace/` and prior outputs.
2. Decompose work into independent tasks.
3. Spawn subagents for non-overlapping tasks.
4. Continue useful main-thread work while subagents run.
5. Collect results, inspect claims, and integrate.
6. Run validation.
7. Report outputs, evidence, and any subagent limitations.

## Failure Handling

- If a subagent times out, proceed with completed work and state the gap.
- If results conflict, compare evidence and preserve uncertainty.
- If subagents are unavailable, fall back to Template A and say delegation was not executed.
```
