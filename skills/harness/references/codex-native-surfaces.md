# Codex-Native Surfaces

The harness must do more than rename `.claude/` → `.agents/` and drop team tools. Codex's real
differentiators are **Codex Threads**, **sandbox/approval policy**, **`config.toml` profiles**,
**non-interactive `codex exec` automation**, **MCP registration**, and optional hooks/subagents.

In the Thread-Native Edition, the interactive spine is:

```text
Orchestrator Thread + Agent Threads + _workspace handoff
```

The automation spine is:

```text
_workspace + codex exec + profiles + hooks + MCP
```

Facts here track codex-cli behavior; verify with `codex --help` / `codex <sub> --help` if a flag is
rejected. See the `codex-cli` skill for the full CLI surface.

## Table of Contents

1. [Codex Threads as the interactive runtime](#1-codex-threads-as-the-interactive-runtime)
2. [Sandbox & approval as the safety lever](#2-sandbox--approval-as-the-safety-lever)
3. [config.toml profiles](#3-configtoml-profiles)
4. [codex exec as the automation spine](#4-codex-exec-as-the-automation-spine)
5. [MCP registration](#5-mcp-registration)
6. [AGENTS.md hierarchy](#6-agentsmd-hierarchy)
7. [_workspace conventions](#7-_workspace-conventions)

---

## 1. Codex Threads as the interactive runtime

Codex Threads are the best interactive stand-in for a multi-agent runtime when using Codex App or
ChatGPT-style workflows.

Treat a thread as a durable specialist room when:

- the work benefits from isolated context,
- the role has a different judgment standard,
- tasks can run in parallel,
- the same specialist role will recur,
- independent review matters,
- the user explicitly asks for multi-thread or multi-agent behavior.

Recommended mapping:

| Harness concept | Codex Thread-Native mapping |
| --- | --- |
| Orchestrator agent | Orchestrator Thread |
| Specialist agent | Agent Thread + `.agents/agents/<role>.md` |
| Message protocol | Thread brief + handoff report |
| Team state | `_workspace/01_thread_board.md` |
| Shared memory | `_workspace/` reports and decisions |
| Parallel execution | multiple Codex Threads, or `codex exec` workers when non-interactive is enough |

The Orchestrator Thread should not normally do specialist work directly. It should decompose,
brief, gate, merge, and evolve.

---

## 2. Sandbox & approval as the safety lever

In a Claude harness, "safety rules" land in CLAUDE.md prose. In Codex, safety is enforced by policy,
not only described — so a harness's safety design should produce concrete sandbox/approval settings.

Two distinct surfaces — do not conflate them:

| Mode | Surface | Control |
| --- | --- | --- |
| Interactive `codex` (TUI) | `-a, --ask-for-approval <untrusted|on-request|never>` | a human approves actions |
| Non-interactive `codex exec` | no approval concept | risk controlled only by `--sandbox` |

`codex exec` never prompts. Passing `--ask-for-approval` to it is an error. So for any automated step
the harness runs, the sandbox is the entire safety boundary:

| `--sandbox` | Use for |
| --- | --- |
| `read-only` | analysis, review, verification. Default for any automated call. |
| `workspace-write` | automated patch generation; writes limited to the work root + `--add-dir` paths |
| `danger-full-access` | avoid unless the user explicitly asks and the run is isolated |

Harness rule: when requirements identify sensitive-data or write boundaries, encode them as the sandbox
level and write scope of each automated step — not only as a sentence in AGENTS.md.

---

## 3. config.toml profiles

`~/.codex/config.toml` holds reusable settings; a `[profiles.<name>]` block bundles model + sandbox +
reasoning effort for a recurring role. Invoke with `-p <name>`. This replaces noisy per-call flag soup
and gives the harness durable, named execution roles.

```toml
# ~/.codex/config.toml
model = "gpt-5.5"

[profiles.review]
model = "gpt-5.5"
model_reasoning_effort = "high"
sandbox_mode = "read-only"

[profiles.patch]
model = "gpt-5.5"
sandbox_mode = "workspace-write"
```

```bash
codex exec -p review "review the diff on this branch for boundary mismatches"
codex exec -p patch  "add the missing 401 test in tests/integration and make it pass"
```

Inline overrides for one-off tweaks: `-c model_reasoning_effort=high`, `-c model="gpt-5.5"`. Use
`--ignore-user-config` when a step must be reproducible regardless of local config.

Harness mapping: each durable agent role in `.agents/agents/` can correspond to a profile. The role
file documents responsibilities; the profile fixes the model/sandbox/effort it runs under.

---

## 4. codex exec as the automation spine

In a Thread-Native Harness, `codex exec` is not the whole orchestration model. It is the **automation
spine** that supports thread orchestration.

Use Codex Threads for human-visible coordination, role identity, isolated context, and handoff review.
Use file-mediated, non-interactive `codex exec` calls for deterministic or repeatable worker jobs:

- independent second opinions,
- read-only audits,
- structured extraction,
- batch reviews,
- scheduled or CI-triggered checks,
- bounded patch generation.

Reliable invocation pattern:

```bash
codex exec   --sandbox read-only   --output-last-message _workspace/03_thread_reports/reviewer.md   --skip-git-repo-check   "$(cat _workspace/02_thread_briefs/reviewer.md)"
```

Essentials:

- `--output-last-message <file>` captures the model's final answer cleanly; stdout mixes in progress
  logs and token counts. Always use it for artifacts.
- `--json` emits a line-per-event stream for pipelines; combine with `--output-last-message` to also
  get the final answer alone.
- `--output-schema <schema.json>` forces the final answer to validate against a JSON Schema.
- stdin carries large context: `git diff main..HEAD | codex exec --sandbox read-only -o out.md "review"`.
- Long runs should write to files in `_workspace/` and be picked up by the Orchestrator Thread later.

Scheduling / recurrence: there is no built-in cron. Wire a recurring `codex exec` call through the
host scheduler and have it read/write `_workspace/`. Document the schedule and sandbox level in the
orchestrator's maintenance section.

Second-opinion pattern: to get an independent review with no authoring context, hand the artifact to a
fresh `codex exec --sandbox read-only` pass and ask it to judge independently. This is useful when a
separate Agent Thread is not necessary or not available.

---

## 5. MCP registration

When a harness role needs an external tool, register it as an MCP server so every Codex run in the
project can reach it — rather than scripting bespoke calls per skill.

```bash
codex mcp list
codex mcp add my-tool -- node mcp-server.js
codex mcp add web-tool --url https://mcp.example.com
codex mcp get my-tool --json
codex mcp remove my-tool
```

Document any MCP dependency in AGENTS.md so the harness is reproducible on a fresh checkout.

---

## 6. AGENTS.md hierarchy

Codex merges AGENTS.md hierarchically: a root `AGENTS.md` plus a nested `AGENTS.md` in a subdirectory,
with the nearer file taking precedence for work under it. Use this instead of cramming everything into one
root file:

- Root `AGENTS.md` — harness purpose, routing rule, thread orchestration rule, review guidelines,
  safety/sandbox policy, change history.
- Scoped `AGENTS.md` — directory-specific rules placed next to the code they govern.

Keep each file a pointer, not a dump: detailed workflows live in `.agents/skills/`, durable roles in
`.agents/agents/`.

---

## 7. _workspace conventions

Thread-native harnesses should use:

```text
_workspace/
  00_requirements.md
  01_thread_board.md
  02_thread_briefs/
  03_thread_reports/
  04_merge_inputs/
  90_decisions.md
```

- Naming: `{phase}_{role}_{artifact}.{ext}` when a flat artifact is enough.
- For thread teams, prefer `02_thread_briefs/<thread-name>.md` and `03_thread_reports/<thread-name>.md`.
- Only final deliverables go to the user-specified path; intermediates stay in `_workspace/` for audit
  and partial reruns.
- Add `_workspace/` to `.gitignore` — it is run state, not source.
