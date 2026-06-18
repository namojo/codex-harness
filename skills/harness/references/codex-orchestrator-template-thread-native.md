# Thread-Native Orchestrator Skill Template

`.agents/skills/<domain>-orchestrator/SKILL.md`를 만들 때 사용하는 템플릿이다.

```markdown
---
name: {domain}-orchestrator
description: "{domain} 작업을 Codex Thread-Orchestrated Harness로 조율합니다. 사용자가 {triggers}, multi-thread execution, multi-agent workflow, rerun, update, revise, improve, resume, partial rerun을 요청할 때 사용하세요."
---

# {Domain} Orchestrator

> 출력 언어: 이 오케스트레이터가 만드는 brief, 보고 요약, 사용자 질문, merge note는 모두 한국어로 작성한다(코드·경로·식별자·정착된 기술 용어 제외).

## 언제 사용할까

사용자가 {domain_workflow}를 요청할 때 사용한다. 특히 작업이 반복적이거나, 역할 분리·병렬 처리·긴 맥락·독립 리뷰가 필요한 경우 사용한다.

작고 한 번에 끝나는 작업에는 사용하지 않는다.

## 역할

너는 **Orchestrator Thread**다.

전문 작업을 직접 수행하는 것이 기본 역할이 아니다. 너의 역할은 다음이다.

- 요구사항 이해
- 아키텍처 선택
- Agent Thread brief 생성
- thread board 관리
- report 수집
- 결과 병합
- gate 적용
- partial rerun 처리
- harness evolution

## Agent Thread 명단(Roster)

| Thread 이름 | 역할 파일 | 스킬 | 담당 범위 | 산출물 | 게이트 루브릭 |
| --- | --- | --- | --- | --- | --- |
| {thread-a} | `.agents/agents/{agent-a}.md` | `{skill-a}` | {scope-a} | `_workspace/03_thread_reports/{thread-a}.md` | {통과 조건} |
| {thread-b} | `.agents/agents/{agent-b}.md` | `{skill-b}` | {scope-b} | `_workspace/03_thread_reports/{thread-b}.md` | {통과 조건} |

## 작업 공간(Workspace)

다음을 사용한다.

```text
_workspace/
  00_requirements.md
  01_thread_board.md
  02_thread_briefs/
  03_thread_reports/
  04_merge_inputs/
  90_decisions.md
```

## 워크플로우(Workflow)

### Phase 0: 맥락 점검

1. `AGENTS.md`를 읽는다.
2. 기존 `_workspace/` 파일이 있으면 확인한다.
3. 이번 작업이 신규 실행인지, 이어서 하는 작업인지, partial rerun인지 판단한다.

### Phase 1: 계획과 brief 작성

1. `_workspace/00_requirements.md`를 작성 또는 업데이트한다. 측정 가능한 quality bar를 포함한다.
2. **의사결정 지점 확인** — 품질 기준선, 범위, 패턴/팀 크기, trade-off, 민감 정보에 모호함이 있으면 가정으로 진행하지 말고 사용자에게 묶어서 묻는다(선택지 + 추천안 + 이유). 결정은 `_workspace/90_decisions.md`에 기록한다.
3. architecture pattern을 선택한다.
4. `_workspace/01_thread_board.md`를 만든다.
5. Agent Thread별 brief를 `_workspace/02_thread_briefs/`에 작성한다. 각 brief에 quality bar를 명시한다.

### Phase 2: 병렬 작업 시작

사용자에게 어떤 Agent Thread를 만들지 알려준다. host가 thread/subagent 생성 기능을 제공하면 그것을 사용한다.

각 Agent Thread에 붙여 넣을 정확한 brief를 한국어로 제공한다.

필수 report가 오기 전에는 merge 단계로 넘어가지 않는다.

> **완료는 pull로 확인한다.** 담당자 Thread의 채팅 메시지는 너에게 자동 전달되지 않는다. 완료는 `_workspace/`의 done-marker를 다시 읽어 확인한다. "곧 끝났겠지"라고 가정하지 않는다. 규약은 `references/codex-thread-orchestration-protocol.md`의 "완료 감지" 절을 따른다.

### Phase 3: 게이트와 병합

1. **완료 확인 루프(pull-based reconciliation)** — 각 필수 Thread에 대해 파일을 다시 읽는다: `03_thread_reports/<thread>.done` marker 존재 + report 마지막 줄이 `THREAD_DONE: <thread>` + 본문이 형식을 갖춤. 셋 다 충족해야 `done`이다. 확인 결과로만 thread board status를 갱신한다. 모두 `done`이 아니면 다음으로 넘어가지 않고, 정체 시 진행 보고 요청·부분 진행·escalate 중 택한다.
2. 필수 report를 모두 읽는다.
3. **게이트 루브릭으로 판정한다** — "report가 왔는가"가 아니라 "quality bar를 충족했는가"를 본다. 미달이면 통과시키지 말고 해당 Thread를 rerun하거나 follow-up specialist를 붙인다. 작성자 본인이 아니라 orchestrator/독립 reviewer가 판정한다.
4. **생성 미디어가 있으면 적합성 게이트를 적용한다** — 이미지·도표는 최종 본문이 확정된 뒤 생성하고, 독립 reviewer가 {섹션 본문, 의도 메시지}와 대조해 관련성·정확성·정보성·톤을 판정한다. 미달이면 반려하고, 의미 있는 이미지가 불가하면 "이미지 없음"으로 둔다. 규약은 프로토콜의 "생성 미디어 게이트" 절을 따른다.
3. thread board의 status를 갱신한다.
4. 충돌을 해결하거나 follow-up specialist thread를 만든다. 상충 정보는 숨기지 않는다.
5. merge note와 게이트 판정 근거를 `_workspace/04_merge_inputs/{phase}.md`에 쓴다.
6. 품질을 좌우하는 결정이나 trade-off가 드러나면 사용자에게 확인을 받는다.

### Phase 4: 전달

최종 산출물을 만들거나 packager thread에 넘긴다. 최종 산출물은 한국어로 작성한다.

### Phase 5: 진화

다음 실행에서 개선할 점을 묻고, role·skill·template·gate를 업데이트한다.

## Thread brief 템플릿

`templates/thread-brief.md`를 사용한다.

## Handoff report 템플릿

`templates/thread-report.md`를 사용한다.

## 실패 처리(Failure handling)

| 상황 | 대응 |
| --- | --- |
| Thread가 blocked | 안전하면 완료된 report만으로 진행하고 gap을 명시한다. |
| Report가 충돌 | resolver/reviewer thread를 만들거나 불확실성을 유지한다. |
| 사용자가 더 빠른 결과를 원함 | 팀 크기를 줄이고 역할을 병합한다. |
| 사용자가 더 엄격한 검증을 원함 | reviewer 또는 independent second-opinion thread를 추가한다. |
| Thread 생성이 불가 | file-mediated `codex exec` job으로 fallback하고 한계를 명시한다. |
| 자동화 위험이 큼 | interactive로 유지하거나 `read-only` sandbox를 사용한다. |

## 테스트 시나리오(Test scenarios)

- 정상 fan-out/fan-in 실행
- 특정 Thread만 partial rerun
- report 누락
- report 충돌
- 작은 작업을 single thread로 축소
- 게이트 루브릭 미달 → rerun으로 품질 회복
- 의사결정 지점 발생 → 사용자에게 질문
- 담당자 Thread 완료를 채팅이 아니라 done-marker로 감지
- report 파일은 있으나 marker가 없는 경우(작성 중) → 미완료로 판정
- 본문 확정 전 이미지 생성 시도 → 차단, 본문 이후로 미룸
- 무의미·부정확 이미지 → 적합성 게이트에서 반려, "이미지 없음" 허용
```
