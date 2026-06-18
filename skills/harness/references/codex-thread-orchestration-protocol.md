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

권장 표:

| Thread | Role | Phase | Status | Input brief | Expected report | Gate |
| --- | --- | --- | --- | --- | --- | --- |
| research-a | Researcher | 1 | ready/running/done/blocked | `02_thread_briefs/research-a.md` | `03_thread_reports/research-a.md` | Phase 1 |
| reviewer | Reviewer | 2 | waiting | ... | ... | Phase 2 |

Status 값:

- `planned`
- `ready`
- `running`
- `blocked`
- `done`
- `merged`
- `superseded`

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

파일 작성이 가능하면 다음에 저장한다.
`_workspace/03_thread_reports/{thread_name}.md`

완료 시 다음을 보고한다.
`THREAD_DONE: {thread_name}`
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
