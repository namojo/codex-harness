# codex-harness

**English** | [한국어](#한국어)

A **Codex-native meta-skill** that builds and evolves project harnesses: domain-specific agent roles, reusable skills, an orchestrator skill, thread briefs, `_workspace/` handoff state, validation tests, and a maintenance loop.

The thread-native edition treats a **Codex Thread** as the primary agent-team execution boundary:

- **Orchestrator Thread**: manager, router, phase controller, merge owner.
- **Agent Threads**: specialist contexts with durable role prompts and handoff reports.
- **Skills**: reusable "how-to" packages used inside each thread.
- **`_workspace/`**: shared file-mediated state for handoffs, partial reruns, and audit trails.
- **`codex exec` / subagents / hooks**: optional accelerators and guardrails, not the only spine.

Point it at a project and ask it to "build a harness," and it scaffolds a small team of specialist agents plus the skills they use — all on Codex surfaces only (`AGENTS.md`, `.agents/skills/`, `.agents/agents/`, `.codex/config.toml`, Codex Threads, `codex exec`, sandbox/approval policy, MCP, optional hooks).

> This is a Codex port of the team-architecture factory pattern from [`revfactory/harness`](https://github.com/revfactory/harness). It preserves the concept but emits Codex-native surfaces only — no `.claude/`, `CLAUDE.md`, or Claude-specific orchestration tools.

## What changed in the Thread-Native Edition

The original Codex port correctly used durable files and Codex-native surfaces. This edition adds the key missing runtime mapping:

```text
Harness concept          Claude-native implementation       Codex thread-native implementation
----------------------  ---------------------------------  -----------------------------------
Orchestrator             Team/manager agent                 Orchestrator Thread
Specialist agent          .claude/agents + team messaging    Agent Thread + role file + skill
Message protocol          SendMessage / TaskCreate           Thread briefs + handoff reports
Shared state              Team task state                    _workspace + thread board
Parallelism               Agent/team runtime                 Multiple Codex threads or codex exec jobs
Review gates              Team protocol + QA agents          Phase gates in orchestrator thread
Evolution                 /harness:evolve                    Harness maintenance + change history
```

The best Codex port of Harness is not:

```text
Claude agent team -> codex exec scripts
```

It is:

```text
Claude agent team -> Codex Thread team
                       + file-mediated handoff
                       + optional codex exec automation
                       + optional subagents
                       + optional hooks
```

## What it produces

When you run the harness skill, it generates:

- **`AGENTS.md`** — a concise pointer: routing rule, thread orchestration rule, safety/sandbox policy, review guidelines, change history.
- **`.agents/agents/<role>.md`** — durable, reusable specialist role definitions.
- **`.agents/skills/<skill>/SKILL.md`** — reusable skills (the "how"), authored with real skill-writing craft.
- **`.agents/skills/<domain>-orchestrator/SKILL.md`** — an Orchestrator Thread skill that briefs, gates, merges, and evolves the team.
- **`_workspace/`** — file-mediated intermediate artifacts for thread handoff, collaboration, audit, and partial reruns.
- **Thread briefs and reports** — copy-pasteable prompts for Agent Threads and standardized handoff reports.
- **Validation** — trigger tests, dry-run scenarios, thread-board checks, and integration-coherence checks for software harnesses.

## Why Codex-native, not a port

- **Codex Threads are execution boundaries.** A thread can act as a durable specialist room with isolated context, role identity, and a handoff report.
- **The Orchestrator is a thread.** It owns decomposition, routing, phase gates, merge decisions, partial reruns, and evolution.
- **File-mediated state makes threads durable.** `_workspace/` carries thread briefs, thread reports, merge inputs, and decisions across sessions.
- **`codex exec` is an automation spine, not the whole runtime.** Use it for independent reviews, structured extraction, read-only audits, and batch checks.
- **Safety is enforced, not described.** Each automated step's risk is bounded by sandbox/profile/hook policy rather than prose alone.
- **Durable roles map to `config.toml` profiles**, MCP servers are registered for external tools, and `AGENTS.md` is used hierarchically.

## Execution modes

The harness chooses the smallest useful runtime:

| Mode | Use when | Runtime shape |
| --- | --- | --- |
| Single Thread | small or sequential task | one Codex thread + skills |
| Thread-Orchestrated Team | recurring, role-separated, parallel, context-heavy work | Orchestrator Thread + Agent Threads |
| Hybrid Thread + `codex exec` | repeatable CLI checks or independent review jobs | threads for coordination, exec for file-backed automation |
| Subagent-in-Thread | host exposes subagents and the task is bounded | agent thread uses subagents internally |
| Scheduled Harness | recurring unattended read-only work | external scheduler + `codex exec` + `_workspace/` |

Default to **Thread-Orchestrated Team** when the user explicitly asks for multi-agent, multi-thread, orchestrator, team, fan-out/fan-in, or harness behavior.

## Installation

The skill lives at `skills/harness/` in this repo. Install it where Codex discovers skills — globally for all projects, or per-project.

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

```text
skills/harness/SKILL.md   ← frontmatter `name: harness`
```

## Usage

In a Codex session, ask in natural language. Triggering phrases include:

- "Build a harness for this project."
- "Design a thread-native orchestrator and specialist agent threads for this workflow."
- "Convert this recurring workflow into a Codex multi-thread harness."
- "Design an agent team / subagent workflow for `<domain>`."
- "Extend the harness — add a `<role>` agent / a `<task>` skill."
- "Audit / repair / sync the harness." (maintenance mode)

The skill runs a workflow: audit → domain analysis → execution-mode selection → thread-native architecture → agent roles → skills → orchestrator → thread workspace → `AGENTS.md` → optional automation → validation → evolution. It reports the architecture, the files it created, validation evidence, and the natural-language prompts you can use to run the harness.

## Repository layout

```text
codex-harness/
├── README.md
├── LICENSE
└── skills/
    └── harness/
        ├── SKILL.md
        ├── templates/
        │   ├── thread-brief.md
        │   └── thread-report.md
        ├── examples/
        │   └── newsletter-thread-harness.md
        └── references/
            ├── codex-domain-analysis.md
            ├── codex-agent-patterns.md
            ├── codex-agent-patterns-thread-native.md
            ├── codex-orchestrator-template.md
            ├── codex-orchestrator-template-thread-native.md
            ├── codex-thread-native-architecture.md
            ├── codex-thread-orchestration-protocol.md
            ├── codex-skill-writing-guide.md
            ├── codex-native-surfaces.md
            ├── codex-qa-verification-guide.md
            ├── codex-examples.md
            └── codex-skill-testing-guide.md
```

## License

MIT — see [LICENSE](LICENSE). Concept adapted from `revfactory/harness`.

---

# 한국어

[English](#codex-harness) | **한국어**

프로젝트 **하네스(harness)를 만들고 진화시키는 Codex 네이티브 메타 스킬**입니다. 도메인별 전문 에이전트 역할, 재사용 가능한 스킬, 오케스트레이터 스킬, 스레드 브리프, `_workspace/` 핸드오프 상태, 검증 테스트, 유지보수 루프를 구성합니다.

Thread-Native Edition은 **Codex Thread를 에이전트 팀의 1급 실행 단위**로 봅니다.

- **Orchestrator Thread**: 팀장, 라우터, phase controller, merge owner.
- **Agent Threads**: 각자 분리된 맥락을 가진 전문 담당자 스레드.
- **Skills**: 각 스레드 안에서 사용하는 재사용 가능한 작업 방식 패키지.
- **`_workspace/`**: 핸드오프, 부분 재실행, 감사 추적을 위한 파일 매개 상태.
- **`codex exec` / subagents / hooks**: 보조 자동화와 안전장치.

프로젝트를 가리키며 "하네스 만들어줘"라고 요청하면, 전문 에이전트 팀과 그들이 사용할 스킬을 Codex 표면(`AGENTS.md`, `.agents/skills/`, `.agents/agents/`, `.codex/config.toml`, Codex Threads, `codex exec`, 샌드박스/승인 정책, MCP, 선택적 hooks)만으로 스캐폴딩합니다.

> 이 스킬은 [`revfactory/harness`](https://github.com/revfactory/harness)의 팀 아키텍처 팩토리 패턴을 Codex로 포팅한 것입니다. 개념은 유지하되 Codex 네이티브 표면만 생성하며, `.claude/`, `CLAUDE.md`, Claude 전용 오케스트레이션 도구는 만들지 않습니다.

## Thread-Native Edition의 핵심 변화

기존 Codex 포팅은 durable file과 Codex-native surface를 잘 사용했습니다. 이번 버전은 여기에 핵심 런타임 매핑을 추가합니다.

```text
Harness 개념              Claude-native 구현                 Codex thread-native 구현
----------------------  ---------------------------------  -----------------------------------
Orchestrator             팀장/매니저 에이전트                 Orchestrator Thread
Specialist agent          .claude/agents + team messaging    Agent Thread + role file + skill
Message protocol          SendMessage / TaskCreate           Thread brief + handoff report
Shared state              Team task state                    _workspace + thread board
Parallelism               Agent/team runtime                 여러 Codex Thread 또는 codex exec 작업
Review gate               Team protocol + QA agents          Orchestrator Thread의 phase gate
Evolution                 /harness:evolve                    Harness maintenance + change history
```

Codex용 Harness의 최적 포팅은 다음이 아닙니다.

```text
Claude agent team -> codex exec scripts
```

다음입니다.

```text
Claude agent team -> Codex Thread team
                       + file-mediated handoff
                       + optional codex exec automation
                       + optional subagents
                       + optional hooks
```

## 무엇을 만드나

하네스 스킬을 실행하면 다음을 생성합니다.

- **`AGENTS.md`** — 라우팅 규칙, 스레드 오케스트레이션 규칙, 안전/샌드박스 정책, 리뷰 가이드, 변경 이력.
- **`.agents/agents/<role>.md`** — 다음 세션에서도 재사용 가능한 전문 에이전트 역할 정의.
- **`.agents/skills/<skill>/SKILL.md`** — 재사용 스킬("어떻게"), 실전 스킬 작성 원칙을 적용해 작성.
- **`.agents/skills/<domain>-orchestrator/SKILL.md`** — briefing, gating, merge, evolution을 맡는 Orchestrator Thread 스킬.
- **`_workspace/`** — 스레드 핸드오프, 협업, 감사, 부분 재실행을 위한 파일 매개 중간 산출물.
- **Thread briefs and reports** — Agent Thread에 붙여 넣을 수 있는 지시문과 표준 완료 보고 형식.
- **검증** — 트리거 테스트, 드라이런 시나리오, thread-board 검증, 소프트웨어 하네스의 통합 정합성 검증.

## 왜 "포팅"이 아니라 Codex 네이티브인가

- **Codex Thread가 실행 경계입니다.** 각 thread는 독립 맥락, 역할 정체성, handoff report를 가진 전문 작업실이 될 수 있습니다.
- **오케스트레이터도 thread입니다.** 작업 분해, 라우팅, phase gate, merge decision, partial rerun, evolution을 맡습니다.
- **파일 매개 상태가 thread를 durable하게 만듭니다.** `_workspace/`가 thread brief, report, merge input, decision을 보존합니다.
- **`codex exec`는 자동화 spine이지 전체 런타임이 아닙니다.** 독립 리뷰, 구조화 추출, read-only audit, batch check에 사용합니다.
- **안전은 설명이 아니라 정책으로 강제합니다.** sandbox/profile/hook 정책으로 자동화 단계의 위험을 제한합니다.
- **재사용 역할을 `config.toml` 프로파일에 매핑**하고, 외부 도구는 MCP 서버로 등록하며, `AGENTS.md`는 계층적으로 사용합니다.

## 실행 모드

하네스는 가장 작은 유용한 런타임을 선택합니다.

| Mode | 언제 쓰나 | Runtime shape |
| --- | --- | --- |
| Single Thread | 작고 순차적인 작업 | 하나의 Codex thread + skills |
| Thread-Orchestrated Team | 반복적, 역할 분리, 병렬, 긴 맥락 작업 | Orchestrator Thread + Agent Threads |
| Hybrid Thread + `codex exec` | 반복 CLI 검사나 독립 리뷰 | 조율은 thread, 자동화는 exec |
| Subagent-in-Thread | host가 subagent를 제공하고 작업이 bounded일 때 | agent thread 내부에서 subagent 사용 |
| Scheduled Harness | 반복되는 unattended read-only 작업 | 외부 scheduler + `codex exec` + `_workspace/` |

사용자가 multi-agent, multi-thread, orchestrator, team, fan-out/fan-in, harness를 명시하면 기본값은 **Thread-Orchestrated Team**입니다.

## 설치

스킬 본체는 이 저장소의 `skills/harness/`에 있습니다. Codex가 스킬을 인식하는 위치에 설치하세요 — 모든 프로젝트에 적용하려면 전역, 특정 프로젝트만이면 프로젝트별로 설치합니다.

### 전역 설치 (모든 프로젝트)

```bash
git clone https://github.com/namojo/codex-harness.git
mkdir -p ~/.agents/skills
cp -r codex-harness/skills/harness ~/.agents/skills/harness
```

업데이트를 쉽게 유지하려면 심볼릭 링크 방식:

```bash
git clone https://github.com/namojo/codex-harness.git ~/codex-harness
ln -s ~/codex-harness/skills/harness ~/.agents/skills/harness
# 이후 업데이트: git -C ~/codex-harness pull
```

### 프로젝트별 설치

```bash
mkdir -p .agents/skills
cp -r /path/to/codex-harness/skills/harness .agents/skills/harness
```

설치 후 Codex가 인식하는지 확인:

```text
skills/harness/SKILL.md   ← frontmatter `name: harness`
```

## 사용법

Codex 세션에서 자연어로 요청합니다. 트리거되는 표현 예시:

- "이 프로젝트에 하네스 만들어줘."
- "이 워크플로우를 위한 thread-native orchestrator와 specialist agent thread를 설계해줘."
- "이 반복 업무를 Codex multi-thread harness로 바꿔줘."
- "`<도메인>`을 위한 에이전트 팀 / 서브에이전트 워크플로우 설계해줘."
- "하네스 확장해줘 — `<역할>` 에이전트 / `<작업>` 스킬 추가."
- "하네스 점검 / 수정 / 동기화해줘." (유지보수 모드)

스킬은 감사 → 도메인 분석 → 실행 모드 선택 → thread-native architecture → 에이전트 역할 → 스킬 → 오케스트레이터 → thread workspace → `AGENTS.md` → 선택적 자동화 → 검증 → 진화 흐름으로 동작합니다.

## 라이선스

MIT — [LICENSE](LICENSE) 참조. 개념은 `revfactory/harness`에서 차용했습니다.
