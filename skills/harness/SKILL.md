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

8. **가장 작은 유용한 팀을 만든다.**  
   작은 작업은 하나의 Thread로 처리한다. 역할 분리, 병렬성, 독립 리뷰, 긴 맥락, 반복성이 있을 때만 여러 Thread를 만든다.

9. **하네스는 진화한다.**  
   실행 후 무엇이 잘 작동했고 무엇이 실패했는지 기록하고, 역할·스킬·템플릿·게이트를 업데이트한다.

## 참고 문서

필요한 문서만 읽어라.

- `references/codex-thread-native-architecture.md`: Codex Thread를 Agent Runtime으로 보는 아키텍처.
- `references/codex-thread-orchestration-protocol.md`: thread board, brief, report, phase gate 규약.
- `references/codex-agent-patterns-thread-native.md`: 기존 Harness 패턴을 Codex Thread 구조로 재해석한 문서.
- `references/codex-orchestrator-template-thread-native.md`: Orchestrator Skill 생성 템플릿.
- `references/codex-native-surfaces.md`: sandbox, approval, config.toml, codex exec, MCP, AGENTS 계층.
- `references/codex-skill-writing-guide.md`: 스킬 작성 가이드.
- `references/codex-skill-testing-guide.md`: 스킬 구조/트리거 검증 가이드.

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

### Phase 1: 도메인과 반복 업무 분석

Agent를 만들기 전에 실제 반복 업무를 이해한다.

`_workspace/00_requirements.md`에 다음을 정리한다.

- 프로젝트/도메인
- 반복 업무
- 입력
- 출력
- 품질 기준
- 제약과 민감 정보
- 병렬 실행 가능한 작업
- 반드시 gate가 필요한 작업
- 재사용 빈도
- 가정
- 미해결 질문

진행에 반드시 필요한 질문만 한다. 명확한 가정으로 안전하게 진행할 수 있으면, 가정을 적고 계속 진행한다.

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
- Gate condition
- Merge rule
- Partial rerun rule
- `_workspace/` data flow
- 실패 처리
- Evolution loop

오케스트레이터에는 반드시 다음 원칙을 넣는다.

> 작업이 너무 작아 별도 Thread가 불필요한 경우를 제외하면, 전문 작업을 직접 수행하지 않는다. 너의 역할은 route, brief, gate, merge, decide다.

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

`AGENTS.md`에 긴 prompt를 모두 넣지 말고, 자세한 내용은 skill/template을 참조하게 한다.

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

중요한 변경은 `AGENTS.md` change history에 기록한다.

## 최종 출력 체크리스트

- [ ] 기존 하네스 점검 완료
- [ ] 요구사항과 가정 정리
- [ ] 실행 모드 선택
- [ ] Thread-Native architecture 선택
- [ ] Orchestrator Thread 정의
- [ ] Agent Threads 정의
- [ ] Thread briefs 생성
- [ ] Handoff report format 생성
- [ ] Agent roles를 `.agents/agents/`에 저장
- [ ] Skills를 `.agents/skills/`에 저장
- [ ] Orchestrator Skill 생성
- [ ] AGENTS.md pointer 업데이트
- [ ] 선택적 Codex 자동화 문서화
- [ ] Claude-only surface 미생성
- [ ] 최종 답변에 실행용 prompt 포함
