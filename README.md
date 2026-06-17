# codex-harness

A **Codex-native meta-skill** that builds and evolves project harnesses: domain-specific agent roles,
reusable skills, an orchestrator skill, an `AGENTS.md` pointer, validation tests, and a maintenance loop.

Point it at a project and ask it to "build a harness," and it scaffolds a small team of specialist
agents plus the skills they use — all on Codex surfaces only (`AGENTS.md`, `.agents/skills/`,
`.agents/agents/`, `.codex/config.toml`, `codex exec`, sandbox/approval policy, MCP).

> This is a Codex port of the team-architecture factory pattern from
> [`revfactory/harness`](https://github.com/revfactory/harness). It preserves the concept but emits
> Codex-native surfaces only — no `.claude/`, `CLAUDE.md`, or Claude-specific orchestration tools.

## What it produces

When you run the harness skill, it generates:

- **`AGENTS.md`** — a concise pointer: routing rule, safety/sandbox policy, review guidelines, change history.
- **`.agents/agents/<role>.md`** — durable, reusable specialist role definitions.
- **`.agents/skills/<skill>/SKILL.md`** — reusable skills (the "how"), authored with real skill-writing craft.
- **`.agents/skills/<domain>-orchestrator/SKILL.md`** — one orchestrator that sequences who does what, when.
- **`_workspace/`** — file-mediated intermediate artifacts for collaboration and partial reruns.
- **Validation** — trigger tests, dry-run scenarios, and (for software harnesses) integration-coherence checks.

## Why Codex-native, not a port

- **Safety is enforced, not described.** Each automated step's risk is bounded by its `--sandbox` level
  (default `read-only`) — not a sentence in a markdown file.
- **File-mediated `codex exec` is the spine.** Main-agent orchestration over `_workspace/` artifacts,
  sequenced with non-interactive `codex exec`, is the default; subagents are an enhancement when the host
  exposes them.
- **Durable roles map to `config.toml` profiles**, MCP servers are registered for external tools, and
  `AGENTS.md` is used hierarchically.

## Installation

The skill lives at `skills/harness/` in this repo. Install it where Codex discovers skills — globally for
all projects, or per-project.

### Global (all projects)

```bash
git clone https://github.com/namojo/codex-harness.git
mkdir -p ~/.agents/skills
cp -r codex-harness/skills/harness ~/.agents/skills/harness
```

Or keep it updatable with a symlink:

```bash
git clone https://github.com/namojo/codex-harness.git ~/codex-harness
ln -s ~/codex-harness/skills/harness ~/.agents/skills/harness
# update later with: git -C ~/codex-harness pull
```

### Per-project

```bash
mkdir -p .agents/skills
cp -r /path/to/codex-harness/skills/harness .agents/skills/harness
```

After installing, confirm Codex can see it:

```
skills/harness/SKILL.md   ← frontmatter `name: harness`
```

## Usage

In a Codex session, ask in natural language. Triggering phrases include:

- "Build a harness for this project."
- "Design an agent team / subagent workflow for `<domain>`."
- "Extend the harness — add a `<role>` agent / a `<task>` skill."
- "Audit / repair / sync the harness." (maintenance mode)

The skill runs an 8-phase workflow (audit → domain analysis → architecture → agent roles → skills →
orchestrator → `AGENTS.md` → validation → evolution) and reports the architecture, the files it created,
validation evidence, and the natural-language prompts you can use to run the harness.

## Repository layout

```
codex-harness/
├── README.md
├── LICENSE
└── skills/
    └── harness/
        ├── SKILL.md
        └── references/
            ├── codex-agent-patterns.md         # execution modes, 6 patterns, role separation
            ├── codex-orchestrator-template.md   # orchestrator skill templates
            ├── codex-skill-writing-guide.md     # skill-authoring craft
            ├── codex-native-surfaces.md         # sandbox/approval, config.toml, codex exec, MCP
            ├── codex-qa-verification-guide.md   # boundary-mismatch & integration coherence
            ├── codex-examples.md                # one end-to-end worked harness
            └── codex-skill-testing-guide.md     # structural / trigger / baseline validation
```

## License

MIT — see [LICENSE](LICENSE). Concept adapted from `revfactory/harness`.
