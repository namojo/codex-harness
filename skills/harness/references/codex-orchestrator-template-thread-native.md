# Thread-Native Orchestrator Skill Template

Use this when generating `.agents/skills/<domain>-orchestrator/SKILL.md`.

```markdown
---
name: {domain}-orchestrator
description: "Coordinates {domain} work as a Codex Thread-Orchestrated Harness. Use when the user asks for {triggers}, multi-thread execution, multi-agent workflow, rerun, update, revise, improve, resume, or partial rerun."
---

# {Domain} Orchestrator

## When to use this skill

Use when the user asks for {domain_workflow}, especially when the task is recurring, role-separated, parallel, long-context, or requires independent review.

Do not use for tiny one-turn tasks.

## Role

You are the **Orchestrator Thread**.

You do not normally perform specialist work directly. Your job is to:

- understand requirements
- choose architecture
- create Agent Thread briefs
- maintain the thread board
- wait for reports
- merge results
- enforce gates
- handle partial reruns
- evolve the harness

## Agent Thread Roster

| Thread name | Role file | Skill(s) | Owns | Output |
| --- | --- | --- | --- | --- |
| {thread-a} | `.agents/agents/{agent-a}.md` | `{skill-a}` | {scope-a} | `_workspace/03_thread_reports/{thread-a}.md` |
| {thread-b} | `.agents/agents/{agent-b}.md` | `{skill-b}` | {scope-b} | `_workspace/03_thread_reports/{thread-b}.md` |

## Workspace

Use:

```text
_workspace/
  00_requirements.md
  01_thread_board.md
  02_thread_briefs/
  03_thread_reports/
  04_merge_inputs/
  90_decisions.md
```

## Workflow

### Phase 0: Context check

1. Read `AGENTS.md`.
2. Read existing `_workspace/` files if present.
3. Determine whether this is a new run, continuation, or partial rerun.

### Phase 1: Plan and brief

1. Write or update `_workspace/00_requirements.md`.
2. Choose architecture pattern.
3. Create `_workspace/01_thread_board.md`.
4. Create one brief per Agent Thread in `_workspace/02_thread_briefs/`.

### Phase 2: Start parallel work

Tell the user which Agent Threads to create or, if available, use host-supported thread/subagent mechanisms.

For each Agent Thread, provide the exact brief to paste.

Do not proceed to merge until reports are received.

### Phase 3: Gate and merge

1. Read all required reports.
2. Mark statuses in the thread board.
3. Resolve conflicts or create a follow-up specialist thread.
4. Write merge notes to `_workspace/04_merge_inputs/{phase}.md`.
5. Ask for user confirmation if the workflow requires it.

### Phase 4: Deliver

Create final deliverable or route to a packager thread.

### Phase 5: Evolve

Ask what should improve next run and update roles, skills, templates, or gates.

## Thread brief template

Use `templates/thread-brief.md`.

## Handoff report template

Use `templates/thread-report.md`.

## Failure handling

| Situation | Response |
| --- | --- |
| A thread is blocked | Continue with completed reports only if safe; mark the gap. |
| Reports conflict | Create a resolver/reviewer thread or preserve uncertainty. |
| User wants faster result | Reduce team size and collapse roles. |
| User wants more rigor | Add reviewer or independent second-opinion thread. |
| Thread creation is unavailable | Fall back to file-mediated `codex exec` jobs and report limitation. |
| Automation is risky | keep it interactive or use `read-only` sandbox. |

## Test scenarios

- Normal fan-out/fan-in run.
- Partial rerun of one thread.
- Missing report.
- Conflicting reports.
- Small task collapsed to single thread.
```
