# Codex-Native Surfaces

The harness must do more than rename `.claude/` → `.agents/` and drop team tools. Codex's real
differentiators are its **sandbox/approval policy**, **`config.toml` profiles**, **non-interactive
`codex exec` automation**, and **MCP registration**. This reference shows how to actually use them so a
generated harness is Codex-native, not a hollow port.

Facts here track codex-cli behavior; verify with `codex --help` / `codex <sub> --help` if a flag is
rejected. See the `codex-cli` skill for the full CLI surface.

## Table of Contents

1. [Sandbox & approval as the safety lever](#1-sandbox--approval-as-the-safety-lever)
2. [config.toml profiles](#2-configtoml-profiles)
3. [codex exec as the automation spine](#3-codex-exec-as-the-automation-spine)
4. [MCP registration](#4-mcp-registration)
5. [AGENTS.md hierarchy](#5-agentsmd-hierarchy)
6. [_workspace conventions](#6-_workspace-conventions)

---

## 1. Sandbox & approval as the safety lever

In a Claude harness, "safety rules" land in CLAUDE.md prose. In Codex, safety is **enforced by policy**,
not described — so a harness's safety design should produce concrete sandbox/approval settings.

Two distinct surfaces — do not conflate them:

| Mode | Surface | Control |
| --- | --- | --- |
| Interactive `codex` (TUI) | `-a, --ask-for-approval <untrusted\|on-request\|never>` | a human approves actions |
| Non-interactive `codex exec` | **no approval concept** | risk controlled **only** by `--sandbox` |

`codex exec` never prompts. Passing `--ask-for-approval` to it is an **error**. So for any automated step
the harness runs, the sandbox is the entire safety boundary:

| `--sandbox` | Use for |
| --- | --- |
| `read-only` | analysis, review, verification. **Default for any automated call.** |
| `workspace-write` | automated patch generation; writes limited to the work root + `--add-dir` paths |
| `danger-full-access` | forbidden unless the user explicitly asks AND the run is in an isolated container |

`--dangerously-bypass-approvals-and-sandbox` (alias `--yolo`) is never used outside an isolated container.

**Harness rule:** when Phase 1 identifies sensitive-data or write boundaries, encode them as the sandbox
level (and `--add-dir` scope) of each automated step in the orchestrator — not as a sentence in AGENTS.md.

---

## 2. config.toml profiles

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

**Harness mapping:** each durable agent role in `.agents/agents/` can correspond to a profile. The role
file documents responsibilities; the profile fixes the model/sandbox/effort it runs under.

---

## 3. codex exec as the automation spine

This is the Codex equivalent of Claude's Workflow/cron orchestration. File-mediated, non-interactive
`codex exec` calls — sequenced by the main agent or a script — are the **primary** orchestration spine
in a typical Codex environment, with subagents as an enhancement only when the host exposes them.

Reliable invocation pattern:

```bash
codex exec \
  --sandbox read-only \
  --output-last-message _workspace/02_review.md \
  --skip-git-repo-check \
  "$(cat _workspace/01_findings.md)\n\nReview the findings above; flag any unverified claim."
```

Essentials:
- **`--output-last-message <file>`** captures the model's final answer cleanly; stdout mixes in progress
  logs and token counts. Always use it for artifacts.
- **`--json`** emits a line-per-event stream (start / tool call / message / done) for pipelines; combine
  with `--output-last-message` to also get the final answer alone.
- **`--output-schema <schema.json>`** forces the final answer to validate against a JSON Schema — use it
  for structured extraction instead of parsing prose.
- **stdin** carries large context: `git diff main..HEAD | codex exec --sandbox read-only -o out.md "review"`.
- **Long runs:** pair with a backgrounded shell and read the output file on completion; don't block.

**Scheduling / recurrence:** there is no built-in cron. Wire a recurring `codex exec` call (read-only by
default) through the host's scheduler (cron, CI, a launch agent) and have it read/write `_workspace/`.
Document the schedule and the sandbox level in the orchestrator's maintenance section.

**Second-opinion pattern:** to get an independent review with no authoring context, hand the artifact to a
fresh `codex exec --sandbox read-only` pass and ask it to judge independently — the Codex stand-in for an
independent reviewer agent. Pass the prior conclusion but instruct it to decide independently, which
reduces echo-chamber agreement.

---

## 4. MCP registration

When a harness role needs an external tool (a DB, a docs service, an API), register it as an MCP server
so every Codex run in the project can reach it — rather than scripting bespoke calls per skill.

```bash
codex mcp list
codex mcp add my-tool -- node mcp-server.js                 # stdio server
codex mcp add web-tool --url https://mcp.example.com         # HTTP server
codex mcp add github  --url https://api.githubcopilot.com/mcp \
    --bearer-token-env-var GITHUB_TOKEN
codex mcp get my-tool --json
codex mcp remove my-tool
```

Codex can also expose **itself** as an MCP server (`codex mcp-server`, stdio) so another agent can call it
as a tool. Document any MCP dependency in AGENTS.md so the harness is reproducible on a fresh checkout.

---

## 5. AGENTS.md hierarchy

Codex merges AGENTS.md **hierarchically**: a root `AGENTS.md` plus a nested `AGENTS.md` in a subdirectory,
with the nearer file taking precedence for work under it. Use this instead of cramming everything into one
root file:

- **Root `AGENTS.md`** — harness purpose, routing rule (when to use the orchestrator skill), review
  guidelines, safety/sandbox policy, change history.
- **Scoped `AGENTS.md`** — directory-specific rules (e.g. `backend/AGENTS.md` for API contract
  conventions) placed next to the code they govern.

Keep each file a pointer, not a dump: detailed workflows live in `.agents/skills/`, durable roles in
`.agents/agents/`.

---

## 6. _workspace conventions

- Naming: `{phase}_{role}_{artifact}.{ext}` — e.g. `01_analyst_requirements.md`.
- Only final deliverables go to the user-specified path; intermediates stay in `_workspace/` for audit
  and partial reruns.
- Add `_workspace/` to `.gitignore` — it is run state, not source.
