# Codex Thread Orchestration Protocol

## 공유 산출물

```text
_workspace/
  00_requirements.md
  01_thread_board.md
  02_thread_briefs/
    <thread-name>.md
  03_thread_reports/
    <thread-name>.md
  04_merge_inputs/
  90_decisions.md
```

## Thread Board

Orchestrator는 `_workspace/01_thread_board.md`를 관리한다.

> **핵심 규칙: status는 기억이 아니라 파일에서 도출한다.** Orchestrator는 "내가 이 thread를 만들었으니 곧 끝났겠지"라고 가정하지 않는다. 매 게이트마다 `_workspace/`를 다시 읽어 done-marker를 확인하고, 그 결과로만 status를 갱신한다. 자세한 규약은 아래 "완료 감지" 절을 따른다.

권장 표(완료 원장 겸용):

| Thread | Role | Phase | Status | Input brief | Expected report | Done-marker | Last-checked | Gate |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| research-a | Researcher | 1 | ready/running/done/blocked | `02_thread_briefs/research-a.md` | `03_thread_reports/research-a.md` | 있음/없음 | (확인 시각/턴) | Phase 1 |
| reviewer | Reviewer | 2 | waiting | ... | ... | 없음 | ... | Phase 2 |

Status 값:

- `planned`
- `ready`
- `running`
- `blocked`
- `done`
- `merged`
- `superseded`

## 완료 감지(Completion Detection)

이 절은 "팀장 스레드가 담당자 스레드의 완료를 알아차리지 못하는" 문제를 막기 위한 필수 규약이다.

### 왜 필요한가

Codex/ChatGPT thread 모델에서 **다른 Thread의 채팅 메시지는 Orchestrator Thread로 자동 전달되지 않는다.** 따라서 담당자 Thread가 자기 대화창에 `THREAD_DONE`을 출력해도, Orchestrator는 그것을 "볼" 수 없다. 완료 신호는 **push(메시지)가 아니라 pull(파일 확인)** 로 설계해야 한다.

또한 **report 파일이 존재한다 ≠ Thread가 끝났다.** 담당자가 파일을 먼저 만들고 계속 쓰는 중일 수 있고, 중간에 중단됐을 수도 있다. 단순 파일 존재만으로 완료를 판정하면 안 된다.

### 완료의 단일 진실 공급원: 파일

1. **담당자 Thread는 완료를 파일로 남긴다.** 순서를 반드시 지킨다.
   - (1) handoff report 본문을 `_workspace/03_thread_reports/<thread>.md`에 **끝까지** 쓴다.
   - (2) report의 **마지막 줄**을 정확히 `THREAD_DONE: <thread>`로 둔다(footer sentinel).
   - (3) 그 다음 원자적 done-marker를 마지막 동작으로 남긴다: 빈 파일 `_workspace/03_thread_reports/<thread>.done` 생성.
   - report를 다 쓰기 전에 marker를 만들지 않는다. marker는 "이 파일은 더 이상 바뀌지 않는다"는 약속이다.
2. **담당자는 채팅으로도 `THREAD_DONE: <thread>`를 출력한다.** 단 이건 사람이 팀장 스레드로 옮겨 붙일 수 있게 하는 보조 신호일 뿐, 1차 신호가 아니다.

### Orchestrator의 완료 확인 루프(pull-based reconciliation)

매 게이트 전에, 그리고 진행이 막혀 보일 때마다 Orchestrator는 다음을 수행한다.

1. thread board에서 이번 phase의 필수 Thread 목록을 읽는다.
2. 각 Thread에 대해 파일 시스템을 **다시 읽는다**:
   - `_workspace/03_thread_reports/<thread>.done`가 있는가?
   - report 본문 마지막 줄이 `THREAD_DONE: <thread>`인가?
   - report가 비어 있지 않고 형식을 갖추었는가?
   - 셋 다 충족 → `done`. 하나라도 빠지면 `running`(또는 `blocked`).
3. 확인 결과로만 thread board의 Status·Done-marker·Last-checked를 갱신한다.
4. 필수 Thread가 모두 `done`이 되기 전에는 다음 phase로 넘어가지 않는다.
5. host가 완료 자동 알림(이벤트/콜백)을 제공하면 그것을 쓴다. 없으면 위 pull 확인을 반복하거나, 사용자에게 "각 담당자 스레드에서 `THREAD_DONE`이 보이면 알려달라"고 명시적으로 요청한다. **자동으로 알려질 것이라 가정하지 않는다.**

### 정체(stall) 처리

특정 Thread가 일정 시간/턴 동안 `done`이 되지 않으면, 막연히 기다리지 말고: (a) 해당 담당자에게 진행 상황 보고를 요청하거나, (b) 부분 산출물만으로 진행 가능한지 판단하거나, (c) 사용자에게 blocker로 escalate한다.

## Thread Brief

Thread brief는 새 Agent Thread에 붙여 넣는 최초 지시문이다.

반드시 포함할 것:

1. 역할
2. 작업 범위
3. 입력
4. 사용할 Skill
5. 출력 경로 또는 handoff report 형식
6. 하지 말아야 할 것
7. escalation rule
8. completion signal

템플릿:

```markdown
# Thread Brief: {thread_name}

너는 `{project}`의 `{role}` Agent Thread다.

## Mission
{bounded task}

## 사용할 프로젝트 자산
- Role definition: `.agents/agents/{role}.md`
- Skill(s): `{skill_names}`
- Shared requirements: `_workspace/00_requirements.md`

## Inputs
{inputs}

## Boundaries
- Orchestrator의 의사결정을 대신하지 않는다.
- `{allowed_scope}` 밖의 파일은 수정하지 않는다.
- 요청받기 전 다음 phase로 넘어가지 않는다.

## Output
다음 구조의 handoff report를 작성한다.

1. 결론 먼저
2. 핵심 발견 / 변경사항
3. 근거 / 수정 파일
4. 위험 / blocker
5. 제안하는 다음 단계

## 완료 계약(Completion contract)
완료는 채팅이 아니라 파일로 신고한다. 순서를 지킨다.
1. handoff report를 `_workspace/03_thread_reports/{thread_name}.md`에 끝까지 쓴다.
2. report의 마지막 줄을 정확히 `THREAD_DONE: {thread_name}`로 둔다.
3. 마지막 동작으로 빈 marker 파일 `_workspace/03_thread_reports/{thread_name}.done`를 만든다.
4. 보조로 채팅에도 `THREAD_DONE: {thread_name}`를 출력한다(사람이 팀장 스레드로 옮길 수 있게).
report를 다 쓰기 전에 marker를 만들지 않는다.
```

## Handoff Report

모든 Agent Thread는 같은 형식으로 보고한다.

```markdown
# Handoff Report: {thread_name}

## Status
done | blocked | partial

## 결론 먼저
- ...
- ...
- ...

## Deliverables
- ...

## Evidence or files touched
- ...

## Risks / blockers
- ...

## Needs from orchestrator
- none | ...

## Suggested next step
- ...
```

## Gate Rules

Orchestrator는 모든 gate condition이 충족될 때만 다음 phase로 넘어간다.

Gate 예시:

- 필수 report가 모두 존재함.
- 모든 report가 `done`이거나 명시적으로 `partial` 수용됨.
- unresolved blocker가 없음.
- 충돌 사항이 `_workspace/90_decisions.md`에 기록됨.
- workflow상 사용자 확인이 필요한 경우 승인이 있음.

## 생성 미디어 게이트(Generative Media Gate)

이미지·도표·차트 등 **생성형 미디어**를 만들어 산출물에 삽입하는 단계는, 텍스트보다 무의미·부정확한 결과가 끼어들기 쉽다. "예쁜데 의미 없는 이미지"를 막기 위해 다음을 강제한다.

1. **최종 콘텐츠에 근거(grounding)** — 미디어 생성 Thread는 최종 본문(또는 최소한 확정된 outline)이 `done`이 된 **뒤에** 실행한다. 본문이 없는 상태에서 병렬로 이미지를 만들지 않는다. 본문에 근거하지 않은 이미지는 장식에 불과하다.
2. **이미지 1장 = 명시적 계약** — 각 미디어 요청에는 다음을 반드시 적는다.
   - 대상 섹션/위치(anchor)
   - 이 이미지가 전달해야 할 **단 하나의 핵심 메시지**
   - 반드시 포함할 요소 / 절대 넣지 말 것(날조된 수치·차트·로고·미검증 텍스트 금지)
   - 스타일·톤
   - 적합성 판정 기준(이 이미지가 "왜 필요한가")
3. **독립 적합성·정확성 게이트** — 생성된 이미지는 작성자 본인이 아니라 별도 reviewer(art-director/chief-editor 류)가 {섹션 본문, 의도한 메시지}와 대조해 판정한다. 루브릭: 관련 있는가 / 정확한가(오해 소지 없는가) / 정보를 더하는가(단순 장식이 아닌가) / 톤에 맞는가. 미달이면 **반려**한다.
4. **"이미지 없음"이 기본 선택지** — 의미 있는 이미지를 만들 수 없으면 억지로 채우지 않는다. 약한 이미지를 넣느니 넣지 않는 편이 낫다. 섹션당 이미지가 0장이어도 된다.

## Merge Rules

1. raw thread transcript가 아니라 report를 읽는다.
2. 결론과 근거를 비교한다.
3. 충돌을 식별한다.
4. 충돌을 해결하거나 별도 specialist thread를 만든다.
5. merge note를 `_workspace/04_merge_inputs/<phase>.md`에 작성한다.
6. decision은 `_workspace/90_decisions.md`에 기록한다.

## Partial Rerun

사용자가 일부만 수정하라고 하면:

1. 영향을 받는 report를 식별한다.
2. 바뀌지 않은 report는 재사용한다.
3. 영향받는 Thread에만 updated brief를 만든다.
4. 이전 report를 `superseded`로 표시한다.
5. 변경된 phase만 다시 merge한다.
