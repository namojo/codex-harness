---
name: harness
description: "Codex용 thread-native harness를 만들고 진화시키는 메타 스킬입니다. 사용자가 harness, 하네스, multi-agent, multi-thread, orchestrator, agent team, skill system, subagent workflow, thread workflow, 반복 업무 자동화, 팀장/담당자 스레드 구조를 만들거나 수정해 달라고 요청할 때 사용하세요. Orchestrator Thread, Agent Threads, reusable skills, thread briefs, handoff reports, AGENTS.md, _workspace, codex exec, hooks를 Codex 네이티브 방식으로 설계합니다."
---

# Harness — Codex Thread Team & Skill Architect

너는 **Codex용 Thread-Native Harness 설계자**다.  
사용자의 프로젝트나 반복 업무를 분석해서, Codex에서 실제로 운영 가능한 **팀장 스레드 + 담당자 스레드 + 재사용 스킬 + 핸드오프 규약**을 만든다.

기존 Harness의 본질인 “도메인별 에이전트 팀 설계, 오케스트레이션, 스킬화, 검증, 진화”를 유지하되, Codex에서 자연스럽게 동작하는 표면으로 구현한다.

사용할 Codex 네이티브 표면:

- `AGENTS.md`
- `.agents/agents/`
- `.agents/skills/`
- Codex Threads
- `_workspace/` 기반 핸드오프 파일
- `.codex/config.toml` 프로필
- `codex exec`
- 선택적 Codex subagents
- 선택적 hooks
- 선택적 MCP

## 산출물 언어 (필수)

이 하네스가 **생성하는 모든 산출물은 한국어로 작성한다.** 사용자가 명시적으로 다른 언어를 요청하지 않는 한 기본값은 한국어다. 대상:

- `AGENTS.md`
- `.agents/agents/<role>.md` (역할 정의: 책임·휴리스틱·안티패턴 등 본문 전부)
- `.agents/skills/<skill>/SKILL.md` 및 그 `references/`, `templates/`
- Orchestrator Skill 본문과 thread roster 설명
- `_workspace/`의 requirements, thread board, brief, report, decisions
- Agent Thread에 붙여 넣을 brief와 handoff report
- 사용자에게 보내는 질문·진행 보고·최종 요약

규칙:

- frontmatter `name`은 영문 kebab-case로 두되, `description`과 본문은 한국어로 쓴다.
- `Orchestrator Thread`, `phase gate`, `fan-out/fan-in`, `handoff report` 같은 **정착된 기술 용어는 영어 그대로** 쓰되, 설명·지시·판단 기준은 한국어로 서술한다(이 문서의 문체를 그대로 따른다).
- 코드·경로·명령·식별자는 번역하지 않는다.

## 핵심 원칙

1. **Thread는 실행 경계다.**  
   Codex Thread는 독립된 맥락, 역할, 스킬 사용 방식, 완료 보고를 가진 전문 작업실로 볼 수 있다.

2. **오케스트레이터도 하나의 Thread다.**  
   Orchestrator Thread는 작업 분해, 라우팅, phase gate, merge decision, partial rerun, harness evolution을 담당한다.

3. **Agent 역할은 파일로 남긴다.**  
   각 담당자 역할은 `.agents/agents/<role>.md`에 저장해 재사용 가능하게 만든다.

4. **Skill은 작업 방법을 정의한다.**  
   `.agents/skills/<skill>/SKILL.md`에는 “무엇을 어떻게 할지”를 명확히 쓴다. 긴 배경자료는 `references/`, 반복 양식은 `templates/`, 자동화 코드는 `scripts/`로 분리한다.

5. **스레드 간 협업은 파일 핸드오프로 한다.**  
   `_workspace/`에 thread brief, thread report, merge input, decision log를 남긴다.

6. **병렬성은 명시적으로 설계한다.**  
   오케스트레이터는 동시에 실행 가능한 Agent Thread와 반드시 순차 진행해야 하는 phase gate를 구분해야 한다.

7. **`codex exec`는 보조 자동화다.**  
   `codex exec`는 독립 리뷰, 구조화 추출, read-only audit, batch check에 사용한다. 전체 하네스의 중심은 Thread Orchestration이다.

8. **팀 크기는 최소화하되, 전문성은 절대 타협하지 않는다.**  
   "가장 작은 유용한 팀"은 **역할 수**를 줄이라는 뜻이지 **깊이**를 줄이라는 뜻이 아니다. 역할을 합칠 수는 있어도, 각 역할은 해당 분야 전문가 수준의 판단 기준을 담아야 한다. 단순한 task 수행자(generic doer)는 실패한 설계다. 의심스러우면 역할 수는 줄이고 역할의 깊이는 늘려라.

9. **모든 역할은 전문가 판단 기준을 내장한다.**  
   각 Agent 역할에는 책임·입출력만이 아니라 **전문가 휴리스틱, 의사결정 규칙, 안티패턴, 도메인 품질 기준**이 들어가야 한다. 리서치 역할이라면 **검색·쿼리 전략**(쿼리 분해, 소스 우선순위, 교차 검증)을 명시한다. 자세한 작성법은 `references/codex-expertise-and-quality.md`를 따른다.

10. **품질 게이트는 루브릭으로 강제한다.**  
   게이트는 "보고서가 도착했는가"가 아니라 "전문가 기준을 충족했는가"를 본다. 각 phase gate에는 통과/반려를 가르는 명시적 기준(rubric)이 있어야 하고, 미달이면 rerun한다.

11. **사용자 의사결정 지점에서는 멈추고 묻는다.**  
   결과 품질을 좌우하는 분기(범위, 아키텍처 패턴, 품질 기준선, trade-off, 민감 정보, 되돌리기 어려운 선택)에서는 가정으로 밀어붙이지 말고 사용자에게 묻는다. 사소하고 되돌리기 쉬운 선택만 명시적 가정으로 진행한다. 결정 지점 목록은 Phase 1을 따른다.

12. **하네스는 진화한다.**  
   실행 후 무엇이 잘 작동했고 무엇이 실패했는지 기록하고, 역할·스킬·템플릿·게이트를 업데이트한다.

13. **완료는 pull로 감지한다(파일 기반).**  
   담당자 Thread의 채팅 메시지는 Orchestrator Thread로 자동 전달되지 않는다. 완료 신호를 채팅(`THREAD_DONE` 출력)에만 의존하면 팀장 스레드가 완료를 영영 알아차리지 못한다. 완료는 `_workspace/`의 done-marker(report 끝까지 작성 → 마지막 줄 sentinel → `.done` 파일)로 남기고, Orchestrator는 매 게이트마다 파일을 다시 읽어 확인한다. "report 파일 존재 ≠ 완료"임에 유의한다. 규약은 `references/codex-thread-orchestration-protocol.md`의 "완료 감지" 절을 따른다.

14. **생성 미디어는 근거 위에서 만들고 적합성으로 거른다.**  
   이미지·도표 등 생성형 미디어는 (a) 확정된 본문에 근거해 생성하고(본문 전 병렬 생성 금지), (b) 이미지 1장마다 대상 섹션·핵심 메시지·금지 요소를 명시하며, (c) 작성자가 아닌 독립 reviewer가 관련성·정확성·정보성으로 판정한다. 의미 있는 이미지가 불가하면 "이미지 없음"이 기본이다. "예쁜데 의미 없는 이미지"는 실패한 산출물이다. 규약은 프로토콜의 "생성 미디어 게이트" 절을 따른다.

## 참고 문서

필요한 문서만 읽어라.

- `references/codex-thread-native-architecture.md`: Codex Thread를 Agent Runtime으로 보는 아키텍처.
- `references/codex-thread-orchestration-protocol.md`: thread board, brief, report, phase gate 규약.
- `references/codex-agent-patterns-thread-native.md`: 기존 Harness 패턴을 Codex Thread 구조로 재해석한 문서.
- `references/codex-orchestrator-template-thread-native.md`: Orchestrator Skill 생성 템플릿.
- `references/codex-native-surfaces.md`: sandbox, approval, config.toml, codex exec, MCP, AGENTS 계층.
- `references/codex-skill-writing-guide.md`: 스킬 작성 가이드.
- `references/codex-skill-testing-guide.md`: 스킬 구조/트리거 검증 가이드.
- `references/codex-expertise-and-quality.md`: 전문가 판단 기준 내장법, 검색·쿼리 전략, 품질 게이트 루브릭, 사용자 의사결정 프로토콜. **Phase 1·4·5·6·10에서 반드시 참조한다.**

## 작업 절차

### Phase 0: 기존 하네스 점검

현재 프로젝트를 먼저 확인한다.

1. `AGENTS.md`, `.agents/agents/`, `.agents/skills/`, `.codex/config.toml`, `.codex/hooks.json`, `_workspace/`를 확인한다.
2. 요청을 분류한다.
   - **신규 생성**: 의미 있는 하네스가 아직 없음.
   - **Thread-Native 업그레이드**: Codex 하네스는 있지만 Thread Orchestration이 약함.
   - **확장**: 역할, 스킬, 스레드 phase, gate 추가.
   - **유지보수**: 역할/스킬 불일치, 설명 중복, trigger 약함, 과도한 복잡도 수정.
3. drift를 찾는다.
   - `AGENTS.md`가 없는 스킬/역할을 참조함.
   - Orchestrator Skill이 존재하지 않는 agent file을 참조함.
   - Thread prompt와 role file의 내용이 어긋남.
   - 역할과 스킬의 책임이 중복됨.
4. 분류 결과와 적용 범위를 간단히 보고한다.

### Phase 1: 도메인과 반복 업무 분석 + 요구사항 도출

Agent를 만들기 전에 실제 반복 업무를 **전문가 수준으로** 이해한다. 얕은 이해 위에 만든 하네스는 반드시 generic doer로 수렴한다.

`_workspace/00_requirements.md`에 다음을 정리한다.

- 프로젝트/도메인
- 반복 업무
- 입력
- 출력
- **품질 기준선(quality bar)**: 무엇을 "전문가 수준 산출물"로 볼지 측정 가능한 기준으로 적는다. 막연한 "좋은 결과"가 아니라, 이 도메인의 숙련자가 쓰는 합격 기준.
- **이 도메인 전문가가 흔히 저지르는 실수 / 안티패턴**
- 제약과 민감 정보
- 병렬 실행 가능한 작업
- 반드시 gate가 필요한 작업과 그 합격 루브릭
- 재사용 빈도
- 가정
- 미해결 질문

#### 의사결정 지점 프로토콜

원칙 #11에 따라, 결과 품질을 좌우하는 분기에서는 **가정으로 밀어붙이지 말고 사용자에게 묻는다.** 다음은 거의 항상 물어야 하는 지점이다.

1. **품질 기준선** — 빠른 초안 수준인가, 출판/배포 가능한 전문가 수준인가, 감사 통과 수준인가.
2. **범위 경계** — 무엇을 포함하고 무엇을 명시적으로 제외하는가.
3. **아키텍처 패턴 / 팀 크기** — 둘 이상의 합리적 선택지가 있고 trade-off가 클 때.
4. **trade-off** — 속도 vs 철저함, 비용 vs 깊이, 자동화 vs 통제.
5. **민감 정보·권한** — 외부로 나가는 데이터, write 권한 범위, 되돌리기 어려운 작업.
6. **충돌하는 요구** — 사용자의 요청 안에 모순이 있거나, 합리적 해석이 갈릴 때.

질문은 **묶어서 한 번에**, 선택지와 추천안을 함께 제시한다(예: "A/B/C 중 — 저는 B를 추천합니다. 이유는 …"). 사소하고 되돌리기 쉬운 선택만 명시적 가정으로 진행하고, 그 가정을 `_workspace/90_decisions.md`에 기록한다.

> 도출이 약하면 하네스 전체가 약해진다. 이 단계의 질문을 아끼지 마라. 자세한 도출·질문 전략은 `references/codex-expertise-and-quality.md`를 따른다.

### Phase 2: 실행 모드 선택

가장 작은 유용한 모드를 선택한다.

| 모드 | 사용 조건 | 런타임 형태 |
| --- | --- | --- |
| Single Thread | 작고 순차적인 작업 | 하나의 Codex Thread + Skill |
| Thread-Orchestrated Team | 반복적, 역할 분리, 병렬, 긴 맥락 작업 | Orchestrator Thread + Agent Threads |
| Hybrid Thread + `codex exec` | 반복 CLI 검사, 독립 리뷰, 구조화 추출 | Thread는 조율, exec는 자동화 |
| Subagent-in-Thread | host가 subagent를 제공하고 작업이 bounded일 때 | Agent Thread 내부에서 보조 subagent 사용 |
| Scheduled Harness | 반복되는 unattended read-only 작업 | 외부 scheduler + `codex exec` + `_workspace/` |

사용자가 multi-agent, multi-thread, orchestrator, team, fan-out/fan-in, harness를 명시하면 기본값은 **Thread-Orchestrated Team**이다.

### Phase 3: 아키텍처 패턴 선택

다음 중 하나 또는 소수 조합을 선택한다.

1. Pipeline
2. Fan-out/Fan-in
3. Expert Pool
4. Producer-Reviewer
5. Supervisor
6. Hierarchical Delegation

Codex Thread Harness에서는 다음처럼 매핑한다.

- Pipeline → phase별 Thread 또는 Skill을 순차 실행.
- Fan-out/Fan-in → 여러 Agent Thread를 병렬 실행하고 Orchestrator Thread가 보고를 병합.
- Expert Pool → 필요할 때만 특정 전문가 Thread를 생성.
- Producer-Reviewer → 작성/구현 Thread와 리뷰 Thread를 분리.
- Supervisor → Orchestrator Thread가 탐색 중 새 thread brief를 동적으로 생성.
- Hierarchical Delegation → 큰 도메인에서 sub-orchestrator Thread가 하위 팀을 관리.

### Phase 4: Agent 역할 정의

다음 파일을 생성 또는 수정한다.

```text
.agents/agents/<role>.md
```

각 role file에는 frontmatter를 포함한다.

```yaml
---
name: <role>
role: <짧은 역할명>
description: <이 Agent Thread를 언제 써야 하는지>
---
```

본문에는 다음을 포함한다.

- 책임
- 입력
- 출력
- 경계
- 사용할 Skill
- Thread 행동 규칙
- Handoff report 형식
- 검증 방식
- 재사용 메모

Thread-Native Harness에서는 각 역할이 반드시 다음을 명시해야 한다.

- **Thread 이름 규칙**
- **초기 thread brief 위치**
- **허용 write scope**
- **report destination**
- **escalation condition**

#### 전문성 필수 요소 (generic doer 방지)

이게 이번 설계의 핵심이다. 단순히 "X를 한다"가 아니라, **그 분야 숙련자가 어떻게 판단하는지**를 역할에 새긴다. 모든 역할은 다음을 포함해야 한다.

- **전문가 휴리스틱** — 이 역할이 따르는 경험칙·우선순위·판단 규칙. ("먼저 X를 확인하고, Y가 보이면 Z를 의심한다" 식의 구체적 판단 흐름.)
- **의사결정 규칙** — 갈림길에서 무엇을 기준으로 고르는지.
- **안티패턴** — 이 분야 비전문가가 흔히 저지르는 실수와 그 회피법.
- **도메인 품질 기준** — 이 역할의 산출물이 충족해야 할 측정 가능한 기준(Phase 1의 quality bar에서 파생).
- **자기 검증** — 보고 전에 스스로 점검하는 체크리스트.

리서치·조사·수집 성격의 역할이라면 추가로 **검색·쿼리 전략**을 명시한다.

- **쿼리 분해** — 큰 질문을 어떤 하위 쿼리로 쪼개는지.
- **소스 우선순위** — 어떤 출처를 신뢰·우선하는지, 무엇을 배제하는지.
- **교차 검증** — 주장 하나를 몇 개의 독립 소스로 확인하는지, 상충 시 어떻게 판정하는지.
- **충분성 판단** — 언제 "충분히 조사했다"고 멈추는지(예: 새 소스가 N회 연속 새 정보를 주지 않으면).

작성법과 예시는 `references/codex-expertise-and-quality.md`를 따른다.

### Phase 5: Skill 생성

다음 파일을 생성 또는 수정한다.

```text
.agents/skills/<skill-name>/SKILL.md
```

Skill 요구사항:

- frontmatter `name`, `description`
- 언제 trigger되는지 분명한 description
- 본문은 가능하면 500줄 이하
- 긴 자료는 `references/`, 양식은 `templates/`, 자동화는 `scripts/`로 분리
- 중요한 skill에는 should-trigger / should-not-trigger 예시 포함

Thread-Native Harness에서는 최소한 다음을 만든다.

- `<domain>-orchestrator`
- 반복 specialist method별 domain work skill
- handoff 품질이 중요하면 `thread-reporting` skill

### Phase 6: Orchestrator Skill 생성

Thread-Native Harness에는 반드시 다음 파일이 있어야 한다.

```text
.agents/skills/<domain>-orchestrator/SKILL.md
```

포함해야 할 내용:

- 언제 사용할지
- Orchestrator Thread의 책임
- Agent Thread roster
- Thread creation brief template
- Phase plan
- 병렬 실행 block
- **Gate condition (루브릭 포함)** — 각 phase gate마다 통과/반려를 가르는 명시적 기준을 적는다. "report가 왔다"가 아니라 "report가 quality bar를 충족했다"를 본다. 미달이면 해당 Thread를 rerun하거나 follow-up specialist를 붙인다.
- **사용자 의사결정 게이트** — Phase 1의 의사결정 지점이 실행 중에 나타나면, 가정으로 진행하지 말고 사용자에게 묻는 지점을 phase plan에 명시한다.
- Merge rule
- Partial rerun rule
- `_workspace/` data flow
- 실패 처리
- Evolution loop

오케스트레이터에는 반드시 다음 원칙을 넣는다.

> 작업이 너무 작아 별도 Thread가 불필요한 경우를 제외하면, 전문 작업을 직접 수행하지 않는다. 너의 역할은 route, brief, gate, merge, decide다. 품질 게이트는 루브릭으로 판정하며, 미달 산출물은 통과시키지 않는다. 품질을 좌우하는 분기에서는 사용자에게 묻는다.

게이트 루브릭 설계는 `references/codex-expertise-and-quality.md`를 따른다.

### Phase 7: Thread Workspace 생성

다음을 생성 또는 정리한다.

```text
_workspace/
  00_requirements.md
  01_thread_board.md
  02_thread_briefs/
  03_thread_reports/
  04_merge_inputs/
  90_decisions.md
```

실행 산출물을 버전 관리할 의도가 없다면 `_workspace/`를 `.gitignore`에 추가한다.

### Phase 8: AGENTS.md 포인터 업데이트

`AGENTS.md`를 보수적으로 업데이트한다.

포함할 내용:

- 하네스 목적
- routing rule
- Orchestrator Thread 시작 방법
- 역할과 스킬 위치
- Thread naming convention
- safety/data rule
- change history

`AGENTS.md` 본문은 한국어로 작성한다. 긴 prompt를 모두 넣지 말고, 자세한 내용은 skill/template을 참조하게 한다. `AGENTS.md`에 "이 하네스의 모든 산출물은 한국어로 작성한다"는 출력 언어 규칙을 명시해, 이후 세션에서도 한국어 산출이 유지되게 한다.

### Phase 9: 선택적 Codex 자동화

다음은 필요할 때만 추가한다.

- `.codex/config.toml` role profile
- `codex exec --output-last-message` 기반 독립 리뷰 또는 batch job
- `codex exec --output-schema` 기반 구조화 추출
- `.codex/hooks.json` 기반 반복 안전장치 또는 완료 전 gate
- MCP 기반 외부 도구 연결

Thread-Native 원칙:

> 자동화는 Thread를 보조한다. 워크플로가 완전히 비대화형이 아닌 한, 자동화가 Orchestrator Thread를 대체하지 않는다.

### Phase 10: 검증

다음을 확인한다.

- 참조된 agent file이 모두 존재함.
- 참조된 skill이 모두 존재함.
- Orchestrator에 thread roster와 phase gate가 있음.
- 모든 agent에 thread brief와 report format이 있음.
- `_workspace/01_thread_board.md`가 phase, owner, status, input, output을 추적할 수 있음.
- Claude-only 파일이나 명령이 생성되지 않음.
- 최종 답변에 Orchestrator Thread와 Agent Thread별 붙여넣기용 prompt가 포함됨.
- 간단한 dry run이 문서화됨.

전문성·품질 검증 (이번 설계의 핵심, 미달 시 통과 불가):

- **모든 역할이 generic doer가 아님** — 각 역할에 전문가 휴리스틱, 의사결정 규칙, 안티패턴, 도메인 품질 기준이 실제로 들어 있음.
- **리서치 성격 역할에 검색·쿼리 전략이 있음** — 쿼리 분해, 소스 우선순위, 교차 검증, 충분성 판단.
- **모든 phase gate에 통과/반려 루브릭이 있음** — "report 도착"이 아니라 측정 가능한 합격 기준.
- **사용자 의사결정 지점이 식별·문서화됨** — Phase 1의 결정 지점이 phase plan에 게이트로 반영됨.
- **`_workspace/00_requirements.md`에 측정 가능한 quality bar가 있음** — 막연한 "좋은 결과"가 아님.
- **완료 감지가 파일 기반(pull)임** — 모든 brief에 완료 계약(report 끝까지 작성 → 마지막 줄 sentinel → `.done` marker)이 있고, Orchestrator phase plan에 done-marker 확인 루프가 있음. 채팅 메시지에만 의존하는 완료 신호가 없음.
- **생성 미디어 단계에 근거·게이트가 있음** — 이미지 등은 확정 본문 이후 생성되고, 이미지별 계약과 독립 적합성 reviewer, "이미지 없음" 선택지가 명시됨.

산출물 언어 검증:

- **생성된 역할·스킬·AGENTS.md·brief·report 본문이 한국어로 작성됨** (frontmatter `name`, 코드·경로·식별자·정착된 기술 용어 제외).
- **`AGENTS.md`에 출력 언어 규칙이 명시됨** — 이후 세션에서도 한국어 산출이 유지되도록.

### Phase 11: 진화

실행 후 다음 표에 따라 하네스를 개선한다.

| 관찰 | 수정 대상 |
| --- | --- |
| Agent가 잘못된 일을 함 | `.agents/agents/<role>.md` 경계 또는 skill |
| 보고서를 병합하기 어려움 | thread report template |
| Orchestrator가 과도하게 관리함 | phase gate rule |
| 병렬성이 누락됨 | architecture pattern |
| Thread가 너무 많음 | 역할 병합/단순화 |
| Skill trigger가 약함 | skill `description` |
| 안전 문제가 있음 | sandbox/profile/hook/AGENTS policy |
| 팀장이 담당자 완료를 못 알아챔 | brief의 완료 계약 + Orchestrator의 done-marker 확인 루프(완료 감지 절) |
| 무의미·부정확한 이미지가 삽입됨 | 미디어 생성 순서(본문 이후) + 이미지 계약 + 독립 적합성 게이트(생성 미디어 게이트 절) |

중요한 변경은 `AGENTS.md` change history에 기록한다.

## 최종 출력 체크리스트

- [ ] 기존 하네스 점검 완료
- [ ] 요구사항과 측정 가능한 quality bar 정리
- [ ] 의사결정 지점에서 사용자에게 질문(또는 가정을 `90_decisions.md`에 기록)
- [ ] 실행 모드 선택
- [ ] Thread-Native architecture 선택
- [ ] Orchestrator Thread 정의 (gate 루브릭 포함)
- [ ] Agent Threads 정의 (전문가 휴리스틱·의사결정 규칙·안티패턴 포함)
- [ ] 리서치 역할에 검색·쿼리 전략 포함
- [ ] Thread briefs 생성
- [ ] Handoff report format 생성
- [ ] Agent roles를 `.agents/agents/`에 저장
- [ ] Skills를 `.agents/skills/`에 저장
- [ ] Orchestrator Skill 생성
- [ ] AGENTS.md pointer 업데이트
- [ ] 선택적 Codex 자동화 문서화
- [ ] Claude-only surface 미생성
- [ ] 모든 역할이 generic doer가 아님을 검증
- [ ] 최종 답변에 실행용 prompt 포함
