# Codex Thread Orchestration Protocol

## Shared artifacts

```text
_workspace/
  00_requirements.md
  01_thread_board.md
  02_thread_briefs/
    <thread-name>.md
  03_thread_reports/
    <thread-name>.md
  04_merge_inputs/
  90_decisions.md
```

## Thread board

The orchestrator maintains `_workspace/01_thread_board.md`.

Recommended table:

| Thread | Role | Phase | Status | Input brief | Expected report | Gate |
| --- | --- | --- | --- | --- | --- | --- |
| research-a | Researcher | 1 | ready/running/done/blocked | `02_thread_briefs/research-a.md` | `03_thread_reports/research-a.md` | Phase 1 |
| reviewer | Reviewer | 2 | waiting | ... | ... | Phase 2 |

Statuses:

- `planned`
- `ready`
- `running`
- `blocked`
- `done`
- `merged`
- `superseded`

## Thread brief

A thread brief is the message pasted into a new Agent Thread.

It must include:

1. Role
2. Task boundary
3. Inputs
4. Skill(s) to use
5. Output path or handoff report format
6. What not to do
7. Escalation rules
8. Completion signal

Template:

```markdown
# Thread Brief: {thread_name}

You are the `{role}` Agent Thread for `{project}`.

## Mission
{bounded task}

## Use these project assets
- Role definition: `.agents/agents/{role}.md`
- Skill(s): `{skill_names}`
- Shared requirements: `_workspace/00_requirements.md`

## Inputs
{inputs}

## Boundaries
- Do not take over orchestrator decisions.
- Do not modify files outside `{allowed_scope}`.
- Do not continue into the next phase unless asked.

## Output
Write or return a handoff report using this structure:

1. Conclusion first
2. Key findings / changes
3. Evidence / files touched
4. Risks / blockers
5. Suggested next step

If writing files, write to:
`_workspace/03_thread_reports/{thread_name}.md`

When done, report: `THREAD_DONE: {thread_name}`.
```

## Handoff report

Every Agent Thread reports in the same shape:

```markdown
# Handoff Report: {thread_name}

## Status
done | blocked | partial

## Conclusion first
- ...
- ...
- ...

## Deliverables
- ...

## Evidence or files touched
- ...

## Risks / blockers
- ...

## Needs from orchestrator
- none | ...

## Suggested next step
- ...
```

## Gate rules

The orchestrator may advance a phase only when all gate conditions are met.

Gate examples:

- all required reports exist
- all reports are `done` or explicitly accepted as `partial`
- no unresolved blocker
- conflicts are recorded in `_workspace/90_decisions.md`
- user approval exists when the workflow requires human confirmation

## Merge rules

1. Read reports, not raw thread transcripts.
2. Compare conclusions and evidence.
3. Identify conflicts.
4. Resolve conflicts or route a new specialist thread.
5. Write merge notes to `_workspace/04_merge_inputs/<phase>.md`.
6. Update `_workspace/90_decisions.md`.

## Partial rerun

When the user asks to revise part of the work:

1. Identify affected reports.
2. Reuse unchanged reports.
3. Create updated thread brief only for affected threads.
4. Mark old report as `superseded`.
5. Merge only the changed phase.
