# Codex Harness Agent Patterns

Use this reference when a harness needs more than a single skill.

## Execution Modes

### Main-Agent Workflow

The current Codex agent performs the whole workflow directly, using files and tools as needed.

Use when:

- The task is small.
- Work is mostly sequential.
- User did not ask for delegation.
- Parallel work would add coordination overhead.

### Codex Subagents

The main agent spawns specialized subagents for bounded work and integrates their results.

Use when:

- The user explicitly asks for subagents, delegation, or parallel agent work.
- Tasks are independent and can be explored or verified in parallel.
- A review pass should be independent from the authoring pass.
- Implementation slices have disjoint write scopes.

Avoid when:

- Work is tiny.
- Agents would edit the same files at the same time.
- The current host does not expose subagent tools.

### File-Mediated Collaboration

Agents and phases communicate through `_workspace/` files.

Use for:

- Large intermediate artifacts.
- Audit trails.
- Cross-session continuity.
- Avoiding noisy main-thread context.

## Six Architecture Patterns

### 1. Pipeline

Sequential dependent stages.

Example:

```text
Explore -> Plan -> Implement -> Verify -> Document
```

Use when each stage depends strongly on the previous output.

### 2. Fan-out/Fan-in

Parallel independent work followed by synthesis.

Example:

```text
Security review
Test review       -> Findings synthesis
UX review
```

Use for independent reviews, research angles, or disjoint implementation slices.

### 3. Expert Pool

A router chooses the right specialist only when needed.

Use when task types vary and invoking every specialist would waste effort.

### 4. Producer-Reviewer

One role creates, another evaluates, then the main agent integrates feedback.

Use when quality criteria are clear and review materially improves the output.

### 5. Supervisor

A central orchestrator decomposes work dynamically and assigns bounded subtasks.

Use when the subtask list is not known until the project is inspected.

### 6. Hierarchical Delegation

Break a large project into layers of responsibility.

Use sparingly in Codex. Prefer a flatter team unless the problem naturally has clear subdomains.

## Role Separation Criteria

Create a separate agent role only when one of these is true:

- **Specialized expertise**: the role needs a different checklist or judgment style.
- **Parallelism**: the role can work independently.
- **Context isolation**: the role should inspect noisy logs, long files, or raw data away from the main thread.
- **Reusable identity**: the same role will be used across future runs.
- **Reviewer independence**: the role should evaluate work it did not author.

Merge roles when:

- Their outputs are always consumed together.
- They use the same context and criteria.
- Coordination cost exceeds the quality gain.

## Agent Definition Template

```markdown
---
name: ExampleAgent
role: Short role label
description: Explains when this agent should be used and what it owns.
---

# ExampleAgent

## Responsibilities

- ...

## Inputs

- ...

## Outputs

- ...

## Boundaries

- ...

## Collaboration Protocol

- Writes intermediate artifacts to `_workspace/`.
- Summarizes findings instead of dumping raw logs.
- Does not modify files outside its assigned scope.

## Verification

- ...

## Reuse Notes

- ...
```
