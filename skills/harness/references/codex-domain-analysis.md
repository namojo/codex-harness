# Codex Domain Analysis & Requirements Elicitation

Supplement to Phase 1. This is the phase where Codex harnesses most often underperform: the model jumps
to designing agents and skills before it actually understands the domain, the recurring workflow, or the
quality bar — so the harness is plausible but wrong.

**Root cause to counteract.** gpt-5.x is biased toward *acting* — producing artifacts quickly — over
*interrogating* ambiguous requirements. A good harness design depends entirely on a correct problem
model. So this phase must deliberately slow the model down: explore, ask, write the requirements down,
and get confirmation **before** any architecture is chosen.

The rule for this phase: **understand before building; ask, don't assume.**

## Table of Contents

1. [Ask vs proceed: the ambiguity test](#1-ask-vs-proceed-the-ambiguity-test)
2. [Elicitation dimensions & question bank](#2-elicitation-dimensions--question-bank)
3. [Repo exploration checklist](#3-repo-exploration-checklist)
4. [Requirements artifact](#4-requirements-artifact)
5. [Confirmation gate](#5-confirmation-gate)

---

## 1. Ask vs proceed: the ambiguity test

Do not interrogate the user about everything — that is its own failure mode. Resolve what you can from
the repo and sensible defaults; ask only about decisions that change the design and that you cannot infer.

Ask a clarifying question when **all** of these hold:

- The answer materially changes the team shape, the skills, or the verification strategy.
- You cannot determine it from the repo, the request, or a strong default.
- Guessing wrong would be expensive to undo (whole agents/skills built around the wrong assumption).

Otherwise: pick the obvious default, **state it explicitly** in the requirements artifact as an
assumption, and proceed. The user can correct an explicit assumption at the confirmation gate; they
cannot correct a silent one.

Batch questions. Ask the 2–5 highest-leverage questions in one pass — not a long interrogation, and not a
slow drip of one question at a time.

---

## 2. Elicitation dimensions & question bank

Cover these dimensions. For each, infer first; ask only the unresolved high-leverage ones. The questions
are a bank to draw from, not a script to read in full.

### Domain & recurring workflow
- What is the repeating task this harness should automate (not the one-off you want today)?
- What does a typical run look like start to finish? What triggers it?
- How often does it run, and what usually changes between runs?

### Inputs
- What does each run start from (a repo, a brief, a dataset, a URL, a prior `_workspace/` result)?
- Where does that input live, and what shape is it in?

### Outputs & format
- What is the concrete deliverable (a report, a PR, a dataset, a deck)? Where should it land?
- Is there a required structure, template, length, or house style?
- Show me one example of a good past output if one exists.

### Quality bar & verification
- How will we know a run succeeded? What does "good" vs "not good enough" look like?
- What must never be wrong (the failure that would be unacceptable)?
- Should claims/outputs be independently verified, and against what?

### Constraints, safety, data
- Any sensitive data, secrets, or paths that automated steps must not touch or must not transmit?
- Should automated steps stay read-only, or do they need to write? Where?
- Is live/current web information required, or is the repo/context self-contained?

### Proficiency & tone
- Inferred from the user's own vocabulary and questions — usually not asked directly. Adjust explanation
  depth and avoid unexplained jargon for less technical users.

### Existing assets
- Is there an existing harness, agent, or skill to extend or reuse rather than rebuild? (Cross-check
  Phase 0 audit.)

---

## 3. Repo exploration checklist

Before (and often instead of) asking, read the project. Inferring from the repo is faster and more
reliable than interrogation. Look for:

- **Stack & entry points** — language, framework, build/test commands, how the app runs.
- **Existing docs** — `AGENTS.md`, READMEs, `docs/`, any spec — these often state the workflow outright.
- **Data model** — schemas, types, key modules and their boundaries (critical for software harnesses).
- **Tests & CI** — what "verified" already means in this project; reuse it as the quality bar.
- **Conventions** — naming, structure, house style to match in generated skills.
- **Existing harness assets** — `.agents/agents/`, `.agents/skills/` to extend rather than duplicate.

Summarize what you learned; do not dump raw file contents.

---

## 4. Requirements artifact

Write your understanding to `_workspace/00_requirements.md` **before** designing the architecture. Writing
it down forces the gaps to surface and gives the user something concrete to correct. Template:

```markdown
# Harness Requirements

## Domain & recurring workflow
<the repeating task, its trigger, its cadence>

## Inputs
<what each run starts from, where it lives, its shape>

## Outputs
<the deliverable, its destination, required format/template/style>

## Quality bar & verification
<what "good" means; the unacceptable failure; how outputs get verified>

## Constraints, safety, data
<sensitive boundaries; read-only vs write; live-web need>

## Assumptions (DEFAULTS I CHOSE — correct me)
<every inferred default, listed explicitly so the user can override>

## Open questions
<the few high-leverage things I could not resolve>

## Proposed direction (one paragraph)
<the architecture pattern and rough team you're leaning toward, and why>
```

---

## 5. Confirmation gate

Do not proceed to Phase 2 (architecture) until the requirements are confirmed.

1. Present `_workspace/00_requirements.md` concisely to the user — especially the **Assumptions** and
   **Open questions** sections, and the one-paragraph proposed direction.
2. Ask the batched clarifying questions (if any) here, in this single pass.
3. Incorporate the answers, then proceed.

For a small, unambiguous request you may collapse this into a one-line confirmation ("Here's what I'll
build and the defaults I assumed — proceed?"), but never skip surfacing the assumptions. A harness built
on an unconfirmed problem model is the single most common way a harness comes out wrong.
