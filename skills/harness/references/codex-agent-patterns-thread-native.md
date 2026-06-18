# Codex Thread-Native Agent Patterns

Harness keeps the six classic team architecture patterns, but maps them to Codex Threads.

## 1. Pipeline

Sequential phases. Each phase can be a thread or a skill.

```text
Orchestrator
  -> Planner Thread
  -> Builder Thread
  -> Reviewer Thread
  -> Packager Thread
```

Use when each phase depends on the previous phase.

## 2. Fan-out/Fan-in

Parallel independent threads followed by synthesis.

```text
                 -> Research A Thread -
Orchestrator     -> Research B Thread - -> Merge Thread/Orchestrator
                 -> Research C Thread -
```

Use for research angles, review dimensions, or disjoint implementation slices.

## 3. Expert Pool

The orchestrator has a roster but starts only the needed threads.

```text
Security Thread     only if auth/payment/secrets touched
Performance Thread  only if latency/scale changed
UX Thread           only if UI changed
Docs Thread         only if public behavior changed
```

Use when invoking every expert would waste effort.

## 4. Producer-Reviewer

Separate authoring and evaluation contexts.

```text
Builder Thread -> Reviewer Thread -> Orchestrator merge
```

Use when independent judgment matters.

## 5. Supervisor

The Orchestrator Thread dynamically creates briefs as unknowns emerge.

```text
Orchestrator inspects project
  -> creates Task A Thread
  -> creates Task B Thread
  -> creates Review Thread
  -> merges
```

Use when tasks are not known until exploration.

## 6. Hierarchical Delegation

A top orchestrator delegates to sub-orchestrator threads, which manage their own specialists.

```text
Top Orchestrator
  -> Backend Orchestrator
      -> API Thread
      -> DB Thread
  -> Frontend Orchestrator
      -> UI Thread
      -> State Thread
```

Use sparingly. Prefer flatter teams unless the domain naturally splits.

## Role separation criteria

Create a new Agent Thread only when one of these is true:

- Specialized expertise
- Parallelism
- Context isolation
- Reusable identity
- Reviewer independence
- Distinct write scope
- Different tool/sandbox profile

Merge roles when:

- outputs are always consumed together
- they use the same context and checklist
- the workflow would spend more effort coordinating than working

## Thread conflict policy

Avoid simultaneous writes to the same files.

For implementation work:

- assign non-overlapping file scopes
- use branch/worktree if needed
- let the orchestrator do final integration
- prefer reviewer threads as read-only
