---
name: harness
description: "Builds and evolves Codex-native thread-orchestrated harnesses: orchestrator threads, specialist agent threads, reusable skills, thread briefs, handoff reports, AGENTS.md routing, optional codex exec automation, optional hooks, and evolution workflows. Use when the user asks to build, configure, port, audit, extend, repair, or evolve a harness, agent team, multi-thread workflow, multi-agent workflow, subagent workflow, or skill system for a Codex project."
---

# Harness — Codex Thread Team & Skill Architect

Design a Codex-native harness for a project. Treat **Codex Threads as the first-class agent-team runtime** when the work benefits from role isolation, parallelism, or repeatable handoffs.

This is not a literal `.claude/` port. Preserve the Harness concept — domain-specific team architecture, specialist agents, reusable skills, orchestration, validation, evolution — but implement it with Codex-native surfaces:

- `AGENTS.md`
- `.agents/agents/`
- `.agents/skills/`
- Codex Threads
- `_workspace/` handoff files
- `.codex/config.toml` profiles
- `codex exec` jobs
- optional Codex subagents
- optional hooks

Do not generate `.claude/`, `CLAUDE.md`, `TeamCreate`, `TaskCreate`, `SendMessage`, Claude model names, or Claude-only plugin commands.

## Core Principles

1. **Thread is an execution boundary.** A Codex Thread can act as a durable specialist room with its own context, role prompt, skill usage, and report format.
2. **The orchestrator is a thread, not just a skill.** The Orchestrator Thread owns decomposition, routing, phase gates, merge decisions, partial reruns, and evolution.
3. **Agent roles remain file-backed.** Define durable roles in `.agents/agents/`; do not leave them only in one-off thread prompts.
4. **Skills define how work is done.** Place reusable methods in `.agents/skills/`, keeping each `SKILL.md` concise and using `references/`, `templates/`, and `scripts/` when useful.
5. **Handoffs are file-mediated.** Use `_workspace/` for thread briefs, reports, decisions, and merge inputs so threads can stay isolated without losing coordination.
6. **Parallelism is explicit.** The orchestrator must identify which tasks can run concurrently and which require gates.
7. **Codex-native automation is optional.** Use `codex exec`, profiles, hooks, and subagents as accelerators or guardrails. Do not make them the only harness spine.
8. **Smallest useful team.** Use a single thread for simple tasks. Use multiple threads only when there is real value: parallelism, role difference, context isolation, reuse, or independent review.
9. **Harnesses evolve.** Capture what worked, what failed, and update roles, skills, prompts, reports, or gates.

## Reference Files

Read only what is needed:

- `references/codex-thread-native-architecture.md`: the Codex Thread-as-Agent runtime model.
- `references/codex-thread-orchestration-protocol.md`: thread board, thread brief, handoff report, phase gate rules.
- `references/codex-agent-patterns-thread-native.md`: six Harness architecture patterns adapted to Codex Threads.
- `references/codex-orchestrator-template-thread-native.md`: templates for generated orchestrator skills.
- `references/codex-native-surfaces.md`: sandbox, approval, `config.toml`, `codex exec`, MCP, AGENTS hierarchy.
- `references/codex-skill-writing-guide.md`: skill-authoring craft.
- `references/codex-skill-testing-guide.md`: structural and trigger validation.

## Workflow

### Phase 0: Harness Audit

Inspect the current project:

1. Check `AGENTS.md`, `.agents/agents/`, `.agents/skills/`, `.codex/config.toml`, `.codex/hooks.json`, and `_workspace/`.
2. Classify the request:
   - **New build**: no meaningful harness exists.
   - **Thread-native upgrade**: existing Codex harness exists but lacks Codex Thread orchestration.
   - **Extension**: add roles, skills, thread phases, or new gates.
   - **Maintenance**: repair drift, improve trigger descriptions, simplify team, or update evolution notes.
3. Detect drift:
   - `AGENTS.md` references missing skills or roles.
   - Orchestrator skill references nonexistent agent files.
   - Thread prompts are stale compared with role files.
   - Skills overlap or duplicate responsibilities.
4. Report the classification and planned scope.

### Phase 1: Domain and Recurring Workflow Analysis

Before designing agents, understand the actual recurring workflow.

Write `_workspace/00_requirements.md` with:

- Project/domain
- Recurring workflow
- Inputs
- Outputs
- Quality bar
- Constraints and sensitive data
- What can run in parallel
- What must be gated
- Expected reuse frequency
- Assumptions
- Open questions

Ask only high-leverage questions. If the design can safely proceed with explicit assumptions, proceed.

### Phase 2: Choose Execution Mode

Choose the smallest useful mode:

| Mode | Use when | Runtime shape |
| --- | --- | --- |
| Single Thread | small or sequential task | one Codex thread + skills |
| Thread-Orchestrated Team | recurring, role-separated, parallel, context-heavy work | Orchestrator Thread + Agent Threads |
| Hybrid Thread + `codex exec` | repeatable CLI checks or independent review jobs | threads for human-visible coordination, exec for file-backed automation |
| Subagent-in-Thread | host exposes subagents and the task is bounded | agent thread uses subagents internally |
| Scheduled Harness | recurring unattended read-only work | external scheduler + `codex exec` + `_workspace/` |

Default to **Thread-Orchestrated Team** when the user explicitly asks for multi-agent, multi-thread, orchestrator, team, fan-out/fan-in, or harness behavior.

### Phase 3: Architecture Pattern

Pick one or combine a small number:

1. Pipeline
2. Fan-out/Fan-in
3. Expert Pool
4. Producer-Reviewer
5. Supervisor
6. Hierarchical Delegation

For Codex Thread Harness, map patterns this way:

- Pipeline → each phase may be one thread or one skill; gates are explicit.
- Fan-out/Fan-in → multiple Agent Threads run in parallel; Orchestrator Thread merges reports.
- Expert Pool → Orchestrator starts only the specialist threads needed for the request.
- Producer-Reviewer → producer thread and reviewer thread have separate context.
- Supervisor → Orchestrator Thread dynamically creates thread briefs as new subtasks appear.
- Hierarchical Delegation → only for large domains; sub-orchestrator threads may own subdomains.

### Phase 4: Agent Role Definition

Create/update:

```text
.agents/agents/<role>.md
```

Each role file must include:

```yaml
---
name: <role>
role: <short role label>
description: <when this agent thread should be used>
---
```

Body sections:

- Responsibilities
- Inputs
- Outputs
- Boundaries
- Skills to use
- Thread behavior
- Handoff report format
- Verification
- Reuse notes

For thread-native harnesses, every role must specify:

- **Thread name convention**
- **Initial thread brief source**
- **Allowed write scope**
- **Report destination**
- **Escalation condition**

### Phase 5: Skill Generation

Create/update:

```text
.agents/skills/<skill-name>/SKILL.md
```

Skill requirements:

- `name` and `description` frontmatter
- Pushy trigger description with scope and boundaries
- Body under about 500 lines
- References/templates/scripts separated when useful
- Should-trigger / should-not-trigger examples for important skills

In thread-native harnesses, create at least:

- `<domain>-orchestrator`
- one domain work skill per recurring specialist method
- optional `thread-reporting` skill when handoff quality is critical

### Phase 6: Orchestrator Skill

Every thread-native harness must have:

```text
.agents/skills/<domain>-orchestrator/SKILL.md
```

It must include:

- When to use
- Orchestrator Thread responsibilities
- Agent Thread roster
- Thread creation brief template
- Phase plan
- Parallel blocks
- Gate conditions
- Merge rules
- Partial rerun rules
- `_workspace/` data flow
- Failure handling
- Evolution loop

The orchestrator must explicitly state:

> Do not do specialist work directly unless the task is too small to justify a thread. Your job is to route, brief, gate, merge, and decide.

### Phase 7: Thread Workspace

Create or update:

```text
_workspace/
  00_requirements.md
  01_thread_board.md
  02_thread_briefs/
  03_thread_reports/
  04_merge_inputs/
  90_decisions.md
```

Add `_workspace/` to `.gitignore` unless the project intentionally versions run artifacts.

### Phase 8: AGENTS.md Pointer

Update `AGENTS.md` conservatively.

Include:

- Harness purpose
- Routing rule
- How to start the orchestrator thread
- Where roles and skills live
- Thread naming convention
- Safety and data rules
- Change history

Do not dump full prompts into `AGENTS.md`; link to skills/templates.

### Phase 9: Optional Codex-Native Automation

Use only when it improves the harness:

- `.codex/config.toml` profiles for repeatable roles
- `codex exec --output-last-message` for independent review or batch jobs
- `codex exec --output-schema` for structured extraction
- `.codex/hooks.json` for repeated safety or completion gates
- MCP for external tools

Thread-native rule:

> Automation supports threads. It does not replace the orchestrator unless the workflow is fully non-interactive.

### Phase 10: Validation

Check:

- All referenced agent files exist.
- All referenced skills exist.
- Orchestrator has a thread roster and phase gates.
- Every agent has a thread brief and report format.
- `_workspace/01_thread_board.md` can track phase, owner, status, input, output.
- No Claude-only files or commands are generated.
- The final answer includes ready-to-paste prompts for the Orchestrator Thread and each Agent Thread.
- A simple dry run is documented.

### Phase 11: Evolution

After each harness run, update:

| Observation | Edit target |
| --- | --- |
| Agent did the wrong work | `.agents/agents/<role>.md` boundaries or skills |
| Reports were hard to merge | thread report template |
| Orchestrator over-managed | phase gate rules |
| Missed parallelism | architecture pattern |
| Too many threads | merge/simplify roles |
| Skill failed to trigger | skill `description` |
| Safety concern | sandbox/profile/hook/AGENTS policy |

Record material changes in `AGENTS.md` change history.

## Output Checklist

- [ ] Existing harness audited.
- [ ] Requirements written with assumptions.
- [ ] Execution mode selected.
- [ ] Thread-native architecture chosen.
- [ ] Orchestrator Thread defined.
- [ ] Agent Threads defined.
- [ ] Thread briefs generated.
- [ ] Handoff report format generated.
- [ ] Agent roles stored under `.agents/agents/`.
- [ ] Skills stored under `.agents/skills/`.
- [ ] Orchestrator skill created.
- [ ] AGENTS.md pointer updated.
- [ ] Optional Codex automation documented.
- [ ] No Claude-only surfaces introduced.
- [ ] Final response includes run prompts.
