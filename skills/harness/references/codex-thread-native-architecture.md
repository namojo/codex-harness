# Codex Thread-Native Architecture

## Thesis

A Codex Thread can be treated as a durable specialist agent room.

In Claude Harness, agent teams depend on runtime tools such as team creation and message passing.
In Codex, the most natural parallel boundary in the app/chat workflow is often the **thread**:

- It keeps a separate context.
- It can hold a stable role.
- It can be revisited.
- It can run in parallel with other threads.
- It can produce a handoff report for an orchestrator thread.

This turns Codex Harness into a **Thread-Orchestrated Harness**.

## Runtime layers

```text
Layer 0: User goal
Layer 1: Orchestrator Thread
Layer 2: Agent Threads
Layer 3: Skills used inside each thread
Layer 4: _workspace handoff files
Layer 5: Optional codex exec / subagents / hooks / MCP
```

## Thread types

### 1. Orchestrator Thread

Owns:

- domain requirements
- task decomposition
- phase gates
- thread briefs
- report merge
- conflict handling
- final delivery
- harness evolution

Does not normally own:

- raw research
- full implementation
- full review
- long artifact generation

### 2. Agent Thread

Owns a bounded specialty:

- research angle
- implementation slice
- review dimension
- writing stage
- packaging stage
- domain-specific analysis

Each Agent Thread receives a **thread brief** and returns a **handoff report**.

### 3. Subagent-in-Thread

When the host supports Codex subagents, an Agent Thread may delegate a smaller bounded subtask internally.
This is secondary. The durable unit remains the thread.

### 4. Exec Worker

For deterministic or semi-automated jobs, the orchestrator or an agent can call:

```bash
codex exec --sandbox read-only --output-last-message _workspace/03_thread_reports/<name>.md "<prompt>"
```

Use for:

- independent second opinion
- read-only audit
- structured extraction
- repeated checks
- backgroundable jobs

## Why threads improve Harness

Thread-native harnesses solve three problems that a single Codex session often has:

1. **Context contamination**: writer, reviewer, researcher, and implementer instructions mix.
2. **Loss of durable specialist identity**: role prompts disappear in one-off messages.
3. **Parallelism bottleneck**: one long conversation serializes independent work.

Thread separation gives:

- isolated memory per role
- reusable thread identities
- easier continuation
- cleaner handoff
- visible progress by specialist

## Thread-first decision rule

Create a separate Agent Thread when at least one is true:

- The work can run independently.
- The role has a different judgment standard.
- The context is long or noisy.
- The same role will recur.
- Independent review matters.
- The user explicitly asks for multi-thread or multi-agent behavior.

Do not create a separate thread when:

- The task is under one short turn.
- The specialist would only echo the orchestrator.
- The outputs are too tightly coupled.
- Coordination cost exceeds benefit.
