# Codex Harness — Worked Example

One complete, end-to-end harness so the model has a concrete target, not just abstract templates.
This is a **fan-out/fan-in research-report harness** built on Codex-native surfaces only. Copy the shape;
adapt the domain.

Scenario: "Build a harness that produces a researched, fact-checked company report."

Architecture: fan-out independent analysts → file-mediated synthesis → independent verification pass.
Execution: main-agent orchestration + file collaboration via `_workspace/`; an independent
`codex exec --sandbox read-only` pass for verification (no subagents required).

```
.
├── AGENTS.md
├── .agents/
│   ├── agents/
│   │   ├── analyst.md
│   │   └── synthesizer.md
│   └── skills/
│       ├── company-research/SKILL.md
│       └── research-orchestrator/SKILL.md
└── _workspace/                      (gitignored; run artifacts)
```

---

## AGENTS.md (root — a pointer, not a dump)

```markdown
# Project Harness

## Purpose
Produce researched, fact-checked company reports.

## Routing
For any "research / report on <company>" request — including rerun, update, improve, partial rerun —
use the `research-orchestrator` skill. Answer trivial questions directly.

## Safety
Automated steps run `codex exec --sandbox read-only`. No `workspace-write` without an explicit write need.

## Review guideline
Keep authoring (analyst, synthesizer) and verification in separate passes. Claims ship only if verified.

## Change history
| Date | Change | Target | Reason |
| --- | --- | --- | --- |
| 2026-06-17 | Initial harness | all | - |
```

---

## .agents/agents/analyst.md (durable role)

```markdown
---
name: analyst
role: Domain research analyst
description: Researches one assigned angle of a company (market, tech, or finance) and writes a sourced
  brief. Use within the research workflow when an angle needs independent coverage.
---

# Analyst

## Responsibilities
- Research exactly one assigned angle; do not stray into others' angles.

## Inputs
- The company name and the assigned angle, from `_workspace/00_input.md`.

## Outputs
- `_workspace/01_analyst_<angle>.md`: findings with a source per claim.

## Boundaries
- One angle only. Summarize; never dump raw pages.

## Collaboration protocol
- Write to your own `_workspace/` file; do not edit another analyst's file.
- If a prior `_workspace/01_analyst_<angle>.md` exists, read it and improve rather than restart.

## Verification
- Every non-obvious claim carries a source. Mark uncertain claims as such.
```

(The `synthesizer.md` role is analogous: reads all `01_analyst_*.md`, resolves conflicts by keeping both
sides with sources, writes `_workspace/02_draft.md`.)

---

## .agents/skills/company-research/SKILL.md (the "how")

```markdown
---
name: company-research
description: "Researches a company along a single angle (market, tech, or finance) and writes a sourced
  brief. Use when an analyst needs to cover one research angle with citations; also for redoing or
  deepening one angle."
---

# Company Research

## When to use this skill
When researching one assigned angle of a company and producing a cited brief.

## Instructions
- Cover only the assigned angle. One claim, one source.
- Prefer primary sources; mark uncertainty explicitly rather than guessing.

## Workflow
1. Read the company + angle from `_workspace/00_input.md`.
2. Gather sources for that angle (use `--search` if live web is available).
3. Write `_workspace/01_analyst_<angle>.md`: each finding followed by its source.
```

---

## .agents/skills/research-orchestrator/SKILL.md (the "who, when, in what order")

```markdown
---
name: research-orchestrator
description: "Coordinates company-report research in Codex. Use for 'research/report on <company>',
  and for rerun, update, improve, revise, or partial rerun continuing from prior _workspace results."
---

# Research Orchestrator

## When to use this skill
When the user asks for a researched company report.

## Instructions
- Codex-native surfaces only. Keep intermediates in `_workspace/`. Verify before final claims.
- Authoring and verification stay in separate passes.

## Roster
| Role | Definition | Skill | Output |
| --- | --- | --- | --- |
| analyst (×N angles) | agents/analyst.md | company-research | _workspace/01_analyst_<angle>.md |
| synthesizer | agents/synthesizer.md | (inline) | _workspace/02_draft.md |
| verifier | (independent codex exec pass) | (inline) | _workspace/03_verdict.md |

## Workflow

### Phase 0: Context check
- If `_workspace/` has prior outputs and the user asked for a partial rerun, reuse them and redo only
  the requested angle/section. If new input, move old run aside. Else start fresh.

### Phase 1: Prepare
- Write company + angles to `_workspace/00_input.md`. Create `_workspace/` if missing.

### Phase 2: Fan-out (analysts)
- For each angle, run the analyst role with company-research, writing `01_analyst_<angle>.md`.
  Angles are independent; run them in parallel if the host exposes subagents, otherwise sequentially.

### Phase 3: Synthesis
- Synthesizer reads all `01_analyst_*.md`, resolves conflicts by keeping both claims with sources,
  writes `02_draft.md`.

### Phase 4: Independent verification
- Hand the draft to a fresh read-only pass that carries no authoring context:
  `codex exec --sandbox read-only --output-last-message _workspace/03_verdict.md
   "$(cat _workspace/02_draft.md)\n\nList any claim lacking a credible source. Be skeptical."`
- Drop or flag unverified claims. Revise once.

### Phase 5: Deliver
- Write the final report to the user's path. Keep `_workspace/` for audit.

## Error handling
| Situation | Response |
| --- | --- |
| An angle returns nothing | proceed and note the gap in the report |
| Conflicting findings | keep both with sources |
| Live web unavailable | state the limitation; rely on provided context |

## Test scenarios
- Normal: "report on Acme" → 00_input → 01_analyst_* → 02_draft → 03_verdict → final.
- Partial rerun: "redeepen the finance angle" → reuse _workspace, rerun one analyst, re-verify.
- Error: web unavailable → orchestrator reports fallback and residual risk.
```

---

## Why this is Codex-native, not a port

- No `TeamCreate` / `SendMessage` / `TaskCreate` / `CLAUDE.md` — collaboration is file-mediated via
  `_workspace/`.
- Verification is a **separate** pass with no authoring context, run through `codex exec --sandbox
  read-only` — the Codex stand-in for an independent reviewer (see `codex-native-surfaces.md`).
- Safety is enforced (sandbox level), not merely described.
- Roles are durable files; the orchestrator carries follow-up keywords and a context-check phase so
  reruns work.
