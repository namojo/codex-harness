# Codex QA & Verification Guide

Use this when a harness builds software (not just documents) and needs a real verification role.
Structural checks ("does the file exist?") are necessary but weak. The defects that reach runtime live
at the **boundaries between components**, and only cross-comparison catches them.

This is the Codex adaptation of the boundary-verification methodology: the principles are tool-agnostic,
but the execution surface is Codex (main-agent grep/read, an independent `codex exec` pass, or a subagent
when the host exposes one) — not Claude teams.

## Table of Contents

1. [The defects QA misses](#1-the-defects-qa-misses)
2. [Integration coherence verification](#2-integration-coherence-verification)
3. [Design principles for a Codex verifier](#3-design-principles-for-a-codex-verifier)
4. [Checklist template](#4-checklist-template)
5. [Verifier role template](#5-verifier-role-template)

---

## 1. The defects QA misses

### Boundary mismatch — the most common defect

Two components are each "correct" in isolation, but the contract at their seam is broken.

| Boundary | Example mismatch | Why it slips through |
| --- | --- | --- |
| API response → client hook | API returns `{ items: [...] }`, hook expects an array | each verified alone passes; never cross-compared |
| Response field → type definition | API sends `thumbnailUrl`, type says `thumbnail_url` | a generic cast hides it from the compiler |
| File path → link/route | page lives at `/dashboard/create`, link points to `/create` | file tree and hrefs never compared |
| State map → actual status writes | map defines a transition the code never performs | only the map's existence is checked, not every writer |
| Endpoint → caller | endpoint exists but nothing calls it | endpoint list and caller list never 1:1 mapped |
| Sync response → async result | API returns `{ status }` now, client reads `data.result` later | sync/async shapes conflated |

### Why static review and "it builds" don't catch these

- **Generics lie:** `fetch<Item[]>()` compiles even when the runtime payload is `{ items: [...] }`.
- **Build success ≠ correct behavior:** casts, `any`, and generics pass the type checker but fail at runtime.
- **Existence ≠ connection:** "does the endpoint exist?" and "does its response match the caller's
  expectation?" are entirely different checks. Only the second prevents runtime failures.

---

## 2. Integration coherence verification

The cross-comparisons a verifier must run. For each, read **both sides at once** and compare the contract.

1. **Producer shape ↔ consumer type.** Extract the object shape the producer emits; extract the type the
   consumer expects; confirm they match, including wrapping (does the producer wrap in `{ data: ... }`,
   and does the consumer unwrap it?). Watch pagination wrappers, snake_case↔camelCase drift, and
   sync-vs-async shape differences.
2. **File path ↔ link/route.** Derive the URL of every page from its file path (strip route groups,
   resolve dynamic segments); collect every link/redirect target; confirm each points at a real page.
3. **State-transition completeness.** Extract allowed transitions from the state map; find every status
   write in the code; confirm each write is allowed (no unauthorized transition) and each mapped
   transition is actually performed somewhere (no dead transition) — especially intermediate→final.
4. **Endpoint ↔ caller 1:1.** List every endpoint and every caller; flag endpoints nothing calls and
   decide whether each is intentional (admin-only) or a missing wire.

Adapt the surface terms (API/hook/route) to the project's stack; the cross-comparison logic is the same.

---

## 3. Design principles for a Codex verifier

### Keep authoring and verification in separate passes

Never let the agent that wrote the code approve its own work in the same active context. Run verification
as a distinct pass. In Codex, three escalating options:

- **Main-agent pass** — the simplest: grep both sides, read them together, report. Fine for most projects.
- **Independent `codex exec` pass** — for a fresh-context second opinion, hand the diff/files to
  `codex exec --sandbox read-only` so the review carries none of the authoring context. (See
  `codex-native-surfaces.md`.) This is the Codex stand-in for an independent reviewer subagent.
- **Subagent pass** — only when the host exposes subagents. Give it read/grep/run capability, not a
  read-only explorer: effective QA runs grep and comparison scripts, not just file reads.

### Prefer cross-comparison over existence

| Weak check | Strong check |
| --- | --- |
| Does the endpoint exist? | Does its response shape match the caller's expected type? |
| Is the state map defined? | Does every status write match a mapped transition? |
| Does the page file exist? | Does every link point to a page that exists? |
| Is strict mode on? | Is type safety bypassed by a generic cast anywhere? |

### Read both sides at the same time

A boundary bug is invisible from one side. The verifier must open producer **and** consumer together —
endpoint and caller, state map and writers, file tree and links. State this explicitly in the role file.

### Verify incrementally, not once at the end

Placing QA only after everything is built lets bugs accumulate and early boundary mismatches propagate
into later modules. Verify each module's seam as soon as it is built (incremental QA).

---

## 4. Checklist template

Embed an adapted version of this in the verifier role file (example shown for a web app):

```markdown
### Integration coherence (web app)

#### API ↔ frontend
- [ ] every response shape matches its caller's expected type
- [ ] wrapped responses ({ items: [...] }) are unwrapped by the caller
- [ ] snake_case ↔ camelCase conversion is consistent end to end
- [ ] sync (202) vs final-result shapes are distinguished on the client
- [ ] every endpoint has a caller that actually invokes it

#### Routing
- [ ] every link/redirect target maps to a real page file
- [ ] route groups are stripped from the URL when resolving paths
- [ ] dynamic segments are filled with the correct parameter

#### State machine
- [ ] every mapped transition is performed somewhere (no dead transition)
- [ ] every status write is a mapped transition (no unauthorized transition)
- [ ] intermediate→final transitions are not missing

#### Data flow
- [ ] DB field names map consistently to API fields to UI types
- [ ] optional fields are handled for null/undefined on both sides
```

---

## 5. Verifier role template

Core sections for `.agents/agents/<verifier>.md` in a build harness:

```markdown
---
name: verifier
role: QA / integration verifier
description: Verifies spec compliance and cross-module integration coherence. Use after a module
  is built, before claiming completion.
---

# Verifier

## Responsibilities
- Verify implementation against spec and, above all, **integration coherence between modules**.

## Verification priority
1. Integration coherence (highest) — boundary mismatch is the main source of runtime errors
2. Functional spec compliance (endpoints / state machine / data model)
3. Design quality
4. Code quality (dead code, naming)

## Method: read both sides together
| Target | Producer side | Consumer side |
| --- | --- | --- |
| response shape | producer's serializer | consumer's typed fetch |
| routing | page file paths | link / redirect targets |
| state transition | the transition map | status-write code |

## Collaboration protocol
- On a finding, report file:line + concrete fix.
- For a boundary issue, notify the owners of **both** sides.
- Distinguish pass / fail / not-verified in the report; never approve own-authored code.
```
