# Thread-Native Orchestrator Skill Template

`.agents/skills/<domain>-orchestrator/SKILL.md`를 만들 때 사용하는 템플릿이다.

```markdown
---
name: {domain}-orchestrator
description: "{domain} 작업을 Codex Thread-Orchestrated Harness로 조율합니다. 사용자가 {triggers}, multi-thread execution, multi-agent workflow, rerun, update, revise, improve, resume, partial rerun을 요청할 때 사용하세요."
---

# {Domain} Orchestrator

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

## Agent Thread Roster

| Thread name | Role file | Skill(s) | Owns | Output |
| --- | --- | --- | --- | --- |
| {thread-a} | `.agents/agents/{agent-a}.md` | `{skill-a}` | {scope-a} | `_workspace/03_thread_reports/{thread-a}.md` |
| {thread-b} | `.agents/agents/{agent-b}.md` | `{skill-b}` | {scope-b} | `_workspace/03_thread_reports/{thread-b}.md` |

## Workspace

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

## Workflow

### Phase 0: Context check

1. `AGENTS.md`를 읽는다.
2. 기존 `_workspace/` 파일이 있으면 확인한다.
3. 이번 작업이 신규 실행인지, 이어서 하는 작업인지, partial rerun인지 판단한다.

### Phase 1: Plan and brief

1. `_workspace/00_requirements.md`를 작성 또는 업데이트한다.
2. architecture pattern을 선택한다.
3. `_workspace/01_thread_board.md`를 만든다.
4. Agent Thread별 brief를 `_workspace/02_thread_briefs/`에 작성한다.

### Phase 2: Start parallel work

사용자에게 어떤 Agent Thread를 만들지 알려준다. host가 thread/subagent 생성 기능을 제공하면 그것을 사용한다.

각 Agent Thread에 붙여 넣을 정확한 brief를 제공한다.

필수 report가 오기 전에는 merge 단계로 넘어가지 않는다.

### Phase 3: Gate and merge

1. 필수 report를 모두 읽는다.
2. thread board의 status를 갱신한다.
3. 충돌을 해결하거나 follow-up specialist thread를 만든다.
4. merge note를 `_workspace/04_merge_inputs/{phase}.md`에 쓴다.
5. workflow상 필요하면 사용자 확인을 받는다.

### Phase 4: Deliver

최종 산출물을 만들거나 packager thread에 넘긴다.

### Phase 5: Evolve

다음 실행에서 개선할 점을 묻고, role·skill·template·gate를 업데이트한다.

## Thread brief template

`templates/thread-brief.md`를 사용한다.

## Handoff report template

`templates/thread-report.md`를 사용한다.

## Failure handling

| 상황 | 대응 |
| --- | --- |
| Thread가 blocked | 안전하면 완료된 report만으로 진행하고 gap을 명시한다. |
| Report가 충돌 | resolver/reviewer thread를 만들거나 불확실성을 유지한다. |
| 사용자가 더 빠른 결과를 원함 | 팀 크기를 줄이고 역할을 병합한다. |
| 사용자가 더 엄격한 검증을 원함 | reviewer 또는 independent second-opinion thread를 추가한다. |
| Thread 생성이 불가 | file-mediated `codex exec` job으로 fallback하고 한계를 명시한다. |
| 자동화 위험이 큼 | interactive로 유지하거나 `read-only` sandbox를 사용한다. |

## Test scenarios

- 정상 fan-out/fan-in 실행
- 특정 Thread만 partial rerun
- report 누락
- report 충돌
- 작은 작업을 single thread로 축소
```
