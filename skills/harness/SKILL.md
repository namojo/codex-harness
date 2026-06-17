---
name: harness
description: "Builds and evolves Codex-native project harnesses: domain-specific agent roles, reusable skills, orchestrator skills, AGENTS.md pointers, validation tests, and maintenance workflows. Use when the user asks to build, configure, audit, extend, repair, or evolve a harness, agent team, subagent workflow, or skill system for a Codex project."
---

# Harness — Codex Agent Team & Skill Architect

Design a Codex-native harness for a project: durable project guidance, specialist agent role files, reusable skills, an orchestrator skill, validation tests, and an evolution loop.

This is a Codex port of the team-architecture factory pattern from `revfactory/harness`. Preserve the concept, but use Codex surfaces only.

## Core Principles

1. **Codex-native surfaces only.** Use `AGENTS.md`, `.agents/skills/`, optional `.agents/agents/`, `.codex/config.toml`, Codex subagents, MCP configuration, hooks, approvals, sandboxing, reviews, and automations. Do not generate `.claude/`, `CLAUDE.md`, Claude commands, `TeamCreate`, `TaskCreate`, `SendMessage`, or Claude-specific model instructions.
2. **Files make the harness durable.** Define reusable agent roles in `.agents/agents/` and reusable workflows in `.agents/skills/`. Avoid hiding role definitions only inside a one-off prompt.
3. **Keep `AGENTS.md` as a pointer, not a dump.** Record scope rules, routing pointers, review guidelines, and change history. Put detailed workflows in skills.
4. **Prefer the smallest useful team.** Start with 2-3 focused agents. Add complexity only when it improves verification, parallelism, or reuse.
5. **Understand before building.** Get the domain, recurring workflow, and quality bar right before choosing any architecture. Ask the high-leverage unknowns, write requirements to `_workspace/00_requirements.md`, and confirm — a harness built on a wrong problem model is the most common failure (see Phase 1).
6. **Harnesses evolve.** After each use, capture feedback and update the relevant agent, skill, orchestrator, or `AGENTS.md` change history.
7. **Validate before claiming completion.** Check file structure, frontmatter, trigger descriptions, data flow, and at least one realistic dry run.

## Reference Files

Read only what is needed:

- `references/codex-domain-analysis.md`: requirements-elicitation framework — ambiguity test, question bank, repo exploration, requirements artifact, confirmation gate. Read in Phase 1, especially when the request is broad or the domain is unfamiliar.
- `references/codex-agent-patterns.md`: execution modes, 6 architecture patterns, role separation criteria, agent file template.
- `references/codex-orchestrator-template.md`: Codex-native orchestrator skill templates.
- `references/codex-skill-writing-guide.md`: skill-authoring craft — pushy descriptions, Why-not-ALWAYS, progressive disclosure, script bundling, reuse design. Read before authoring any skill in Phase 4.
- `references/codex-native-surfaces.md`: how to actually use Codex's real differentiators — sandbox/approval as the safety lever, `config.toml` profiles, `codex exec` automation, MCP, hierarchical AGENTS.md. Read when wiring execution and safety.
- `references/codex-qa-verification-guide.md`: boundary-mismatch defects, integration coherence cross-checks, incremental QA, verifier role template. Read when the harness builds software.
- `references/codex-examples.md`: one complete end-to-end harness (AGENTS.md + agents + skills + orchestrator + `_workspace` flow). Read when you want a concrete target.
- `references/codex-skill-testing-guide.md`: structural validation, trigger testing, with-skill vs baseline testing.

## Workflow

### Phase 0: Harness Audit

First inspect the current project state.

1. Check for `AGENTS.md`, `.agents/agents/`, `.agents/skills/`, `.codex/config.toml`, and `_workspace/`.
2. Classify the request:
   - **New build**: no meaningful harness exists.
   - **Extension**: existing harness needs new agents, skills, or workflow branches.
   - **Maintenance**: audit, repair, synchronize, or update existing harness.
3. Compare `AGENTS.md` pointers with actual files. Report drift when a referenced agent or skill is missing, stale, duplicated, or unreferenced.
4. Report the classification and the planned scope to the user, and get confirmation before building. For maintenance requests, skip unrelated phases and edit only the necessary files.

### Phase 1: Domain Analysis & Requirements Elicitation

This is where Codex harnesses most often fail: the model designs agents and skills before it understands the domain, the recurring workflow, or the quality bar. gpt-5.x is biased toward acting over interrogating ambiguous requirements, so this phase must deliberately counteract that. **The rule for this phase: understand before building; ask, don't assume.** Use `references/codex-domain-analysis.md` for the full elicitation framework.

1. **Explore the repo first.** Read stack, entry points, existing docs, data model, tests/CI, conventions, and existing harness assets. Inferring from the repo is faster and more reliable than interrogating the user.
2. **Characterize the problem** across all dimensions: domain & recurring workflow, inputs, outputs & format, quality bar & verification, constraints/safety/data, proficiency. Resolve what you can from the repo and strong defaults.
3. **Ask the high-leverage unknowns.** Apply the ambiguity test (`codex-domain-analysis.md` §1): ask only when the answer changes the design, cannot be inferred, and is costly to undo. Batch 2–5 questions in one pass — not a long interrogation, not a one-at-a-time drip.
4. **Write `_workspace/00_requirements.md`** before any architecture. List every inferred default explicitly under an Assumptions section so the user can override it; a silent assumption cannot be corrected.
5. **Confirmation gate.** Present the requirements (especially Assumptions, Open questions, and a one-paragraph proposed direction) and get confirmation before Phase 2. For a small unambiguous request, collapse to a one-line confirmation — but never skip surfacing the assumptions.

### Phase 2: Team Architecture Design

Choose an architecture pattern from the six harness patterns:

- Pipeline
- Fan-out/Fan-in
- Expert Pool
- Producer-Reviewer
- Supervisor
- Hierarchical Delegation

Use `references/codex-agent-patterns.md` when the choice is not obvious.

Codex execution mode guidance. In a typical Codex environment the **spine is main-agent orchestration over file-mediated `_workspace/` artifacts, sequenced with non-interactive `codex exec` calls** — subagents are an enhancement, not the default. Invert the Claude-team emphasis accordingly.

- **Single main-agent workflow**: use when one agent can do the work with clear steps.
- **File-mediated collaboration** (primary spine): use `_workspace/` artifacts to pass intermediate outputs between roles and across sessions; sequence steps with `codex exec` (see `references/codex-native-surfaces.md`).
- **Codex subagents** (enhancement): use only when the user explicitly asks for subagents/delegation, or the host session already provides an authorized subagent workflow. Use for read-heavy exploration, independent reviews, verification, or disjoint implementation slices.
- **Hybrid**: use main-agent orchestration plus subagents for specific phases, then integrate in the main thread.

Encode safety as policy, not prose: each automated step's risk is bounded by its `--sandbox` level (default `read-only`), per `references/codex-native-surfaces.md`. Recurring durable roles can map to `config.toml` profiles.

### Phase 3: Agent Role Definition

Before creating a new role, compare against existing `.agents/agents/` files.

Create or update:

```text
.agents/agents/<AgentName>.md
```

Use frontmatter:

```yaml
---
name: AgentName
role: Short role label
description: One or two sentences with trigger context.
---
```

Recommended body sections:

- Responsibilities
- Inputs
- Outputs
- Boundaries
- Collaboration Protocol
- Verification
- Reuse Notes

Optional runtime profile:

```text
.agents/agents/<agent_name>/agent.json
```

Only create `agent.json` when the current host or project actually uses it. Do not invent runtime keys that Codex will not read. If unsure, keep the durable role in markdown and let the orchestrator skill provide invocation prompts.

### Phase 4: Skill Generation

Before creating a new skill, compare against existing `.agents/skills/`.

Create or update:

```text
.agents/skills/<skill-name>/SKILL.md
```

Skill requirements:

- `name` and `description` in YAML frontmatter.
- A description that names the task, trigger phrases, and boundaries.
- Body under about 500 lines.
- References moved to `references/` when details are long.
- Optional `scripts/` for deterministic repeated work.
- Optional `assets/` for output templates or static resources.

Body sections should normally include:

- `## When to use this skill`
- `## Instructions`
- `## Workflow`

Skill quality is harness quality. Apply the authoring craft in `references/codex-skill-writing-guide.md`:

- **Pushy descriptions.** The description is the only trigger. State what the skill does + concrete trigger situations + follow-up keywords (rerun, update, revise), and name the boundary against similar-but-wrong cases.
- **Explain Why, not ALWAYS/NEVER.** A model that understands the reason judges edge cases correctly.
- **Generalize, don't overfit.** Fix problems at the principle level, not for one example.
- **Stay lean.** Body under ~500 lines; move long detail to `references/` with a pointer; imperative voice.
- **Bundle recurring scripts** into `scripts/` when transcripts show the same helper rewritten each run.

Use `references/codex-skill-testing-guide.md` for validation.

### Phase 5: Orchestrator Skill

Every non-trivial harness should have one orchestrator skill:

```text
.agents/skills/<domain>-orchestrator/SKILL.md
```

The orchestrator coordinates agents and skills. It should include:

- Trigger description with follow-up keywords such as update, rerun, revise, improve, resume, partial rerun.
- Agent roster with roles, related skills, and expected outputs.
- Workflow phases.
- `_workspace/` data flow.
- Error handling.
- Test scenarios.
- Maintenance and feedback loop.

Use `references/codex-orchestrator-template.md` for templates.

### Phase 6: AGENTS.md Pointer

Update `AGENTS.md` conservatively.

Include:

- Harness purpose and scope.
- Routing rule: when to use the orchestrator skill.
- Review guidelines.
- Safety/data rules.
- Change history.

Avoid duplicating full agent and skill definitions in `AGENTS.md`; those live in `.agents/`.

### Phase 7: Validation

Run right-sized checks:

1. Structure exists: `AGENTS.md`, `.agents/skills/`, `_workspace/` (gitignored), and agent files when used.
2. Every `SKILL.md` has valid frontmatter and a pushy trigger description with follow-up keywords.
3. Orchestrator references existing agents and skills.
4. No Claude-only paths or tools were generated.
5. Safety is encoded as policy: each automated step states its `--sandbox` level; no `workspace-write` or `danger-full-access` without an explicit need.
6. At least one realistic dry-run prompt is documented.
7. For important skills, create should-trigger and should-not-trigger examples.
8. For software-building harnesses, the verifier does integration-coherence cross-checks (not just existence), per `references/codex-qa-verification-guide.md`.

Keep authoring and verification in separate passes. For an independent review with no authoring context, hand the artifact to a fresh `codex exec --sandbox read-only` pass (see `references/codex-native-surfaces.md`) — or a subagent when the host exposes one. If neither is available, do a local structural review and say what was not executed.

### Phase 8: Evolution

After harness use, offer a small feedback loop:

- What result quality issue appeared?
- Was a role missing or redundant?
- Did a skill fail to trigger?
- Did the workflow need a new checkpoint or safety rule?

Map feedback to edits:

| Feedback | Edit target |
| --- | --- |
| Output quality | Relevant skill instructions |
| Missing expertise | `.agents/agents/` and orchestrator roster |
| Workflow order | Orchestrator skill |
| Trigger miss | Skill `description` |
| Safety concern | sandbox level / `config.toml` / approvals (see `references/codex-native-surfaces.md`); record the rule in `AGENTS.md` |

Record material changes in `AGENTS.md` change history.

## Output Checklist

- [ ] `AGENTS.md` contains a concise harness pointer and change history.
- [ ] `.agents/agents/` contains durable role definitions when roles are part of the harness.
- [ ] `.agents/skills/` contains reusable skills and one orchestrator skill for non-trivial workflows.
- [ ] `_workspace/` is used for intermediate artifacts.
- [ ] No `.claude/`, `CLAUDE.md`, `TeamCreate`, `TaskCreate`, `SendMessage`, Claude model names, or Claude-only command surfaces were introduced.
- [ ] `_workspace/00_requirements.md` was written and confirmed with the user before architecture was chosen; inferred defaults are listed explicitly as assumptions.
- [ ] New skills were checked for duplicate scope before creation.
- [ ] New agents were checked for duplicate responsibilities before creation.
- [ ] Skill descriptions are pushy and include follow-up keywords; bodies stay under ~500 lines.
- [ ] Safety is encoded as sandbox level (default `read-only`) per automated step, not just prose.
- [ ] Authoring and verification are separate passes; software harnesses do integration-coherence checks.
- [ ] Dry-run and trigger tests are documented or executed.
- [ ] The final response lists the harness architecture, agents, skills, validation evidence, and natural-language prompts the user can use to run it.
