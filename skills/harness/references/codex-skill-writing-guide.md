# Codex Skill Writing Guide

Supplement to Phase 4. Use this when authoring or revising any `.agents/skills/<name>/SKILL.md`.
The harness produces skills, so skill-writing craft is core to harness quality — not an afterthought.

## Table of Contents

1. [Description writing](#1-description-writing)
2. [Body style](#2-body-style)
3. [Output format and examples](#3-output-format-and-examples)
4. [Progressive disclosure](#4-progressive-disclosure)
5. [When to bundle scripts](#5-when-to-bundle-scripts)
6. [What not to include](#6-what-not-to-include)
7. [Skill reuse design](#7-skill-reuse-design)

---

## 1. Description writing

The `description` is the only trigger mechanism. The host model sees only `name` + `description` when
deciding whether to load a skill — never the body. So the description must do all the routing work.

### Trigger reality

A model tends NOT to invoke a skill for tasks it can handle with its own tools. "Read this PDF" may not
trigger a PDF skill even with a perfect description. Complex, multi-step, specialized tasks trigger more
reliably. Write descriptions slightly **"pushy"** to compensate for this conservative bias.

### Principles

1. State **what the skill does** AND **the concrete trigger situations**.
2. Name boundary conditions that distinguish it from similar-but-wrong cases.
3. Include follow-up keywords (rerun, update, revise, improve, partial rerun) so later requests still trigger.

### Good

```yaml
description: "Reads PDF files; extracts text/tables; merges, splits, rotates, watermarks, encrypts,
  and OCRs them. Use whenever a .pdf file is mentioned or a PDF deliverable is requested — especially
  when conversion, editing, or analysis is needed rather than a plain read."
```

### Bad

- `"A skill that processes data"` — too vague; no file type, no action, no trigger.
- `"PDF-related work"` — no concrete verbs, no trigger situation.

---

## 2. Body style

### Explain Why, not ALWAYS/NEVER

A model that understands the reason judges edge cases correctly. Context beats coercion.

**Bad:** `ALWAYS use the table extractor. NEVER use the text extractor for tables.`

**Good:** `Use the table extractor for tables: the text extractor flattens rows/columns and loses cell
structure, while the table extractor detects cell boundaries and returns structured data.`

### Generalize, don't overfit

When a test or feedback exposes a problem, fix it at the principle level, not for the one example.

**Overfit:** `If a "Q4 Revenue" column exists, convert it to numeric.`

**Generalized:** `If a column name implies a quantity (revenue, amount, count, price), convert it to
numeric; keep the original value when conversion fails.`

### Imperative voice

Write "do X", "use Y" — a skill is an instruction sheet, not prose.

### Spend context deliberately

The context window is a shared resource. For each sentence ask:
- "Does the model already know this?" → delete.
- "Will the model err without it?" → keep.
- "Would one concrete example replace this paragraph?" → replace it.

---

## 3. Output format and examples

When output shape matters, show the exact template:

```markdown
## Report structure
Follow this template exactly:

# [Title]
## Summary
## Key findings
## Recommendations
```

Examples beat long explanations:

```markdown
## Commit message format
Input: add JWT-based user authentication
Output: feat(auth): implement JWT-based authentication
```

---

## 4. Progressive disclosure

Three-tier loading keeps context lean:

| Tier | Loaded when | Size target |
| --- | --- | --- |
| Metadata (`name` + `description`) | always in context | ~100 words |
| `SKILL.md` body | on trigger | < 500 lines |
| `references/`, `scripts/` | only when needed | unbounded (scripts run without loading) |

**Pattern A — domain split:** put per-domain detail in `references/` and load only the relevant file.

```
bigquery-skill/
├── SKILL.md            (overview + domain selector)
└── references/
    ├── finance.md      ← loaded only for revenue questions
    ├── sales.md
    └── product.md
```

**Pattern B — conditional detail:** keep the common path in the body, link the rare path.

```markdown
## Editing a document
Simple edits: modify the XML directly.
**If tracked changes are needed:** see references/redlining.md
```

**Pattern C — large reference files:** any reference over ~300 lines starts with a Table of Contents.

---

## 5. When to bundle scripts

Watch the transcripts from dry runs / test runs. These signals mean "bundle it":

| Signal | Action |
| --- | --- |
| The same helper script is rewritten across runs | bundle it in `scripts/` |
| The same install command runs every time | state the dependency step in the skill |
| The same multi-step approach recurs | document it as a standard procedure in the body |
| The same error then the same workaround recurs | document the known issue and its fix |

Bundled scripts must be execution-tested before shipping.

---

## 6. What not to include

- README / CHANGELOG / installation guides — supporting docs, not skill instructions.
- Meta-info about how the skill was built (test results, iteration history).
- User-facing manuals — a skill is an instruction sheet for an agent, not for a human.
- General knowledge the model already has.

---

## 7. Skill reuse design

Before creating a new skill, check `.agents/skills/` for overlap. Repeated harness builds accumulate
near-duplicate skills under different names.

| Situation | Action |
| --- | --- |
| Existing skill fully covers the new need | do not create — wire the existing skill to the agent |
| Existing skill partially covers and can generalize | generalize and extend the existing skill |
| Partial overlap but domain specialization is intended | create the new skill — keep them separate |
| Scope is genuinely different | create the new skill |

**Principle:** the more a skill focuses on one role, the more reusable it is and the less it duplicates.

### How far to generalize

Generalization is unbounded, so stop at the **intended responsibility**. Strip accidental coupling,
keep intended specialization. "fintech risk-assessment PDF" → drop fintech → "assessment-report PDF"
(stop here if reports are the responsibility) → drop assessment → "PDF formatting" (reuse if it already
exists). Extending a skill changes the behavior of agents that depend on it — check dependents first and
reflect the widened scope in the `description`.
