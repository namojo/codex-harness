# Codex Skill Testing Guide

스킬은 만든 직후 검증한다. 이 가이드는 Phase 10(검증)에서 따른다. 목표는 "스킬이 올바른 때에 발동하고, 참조가 깨지지 않으며, Thread 간 handoff가 실제로 맞물리는지"를 확인하는 것이다.

## 검증 4축

1. **Trigger 검증** — 의도한 요청에 발동하고, 무관한 요청에는 발동하지 않는가.
2. **구조 정합성** — 참조된 모든 파일·역할·스킬이 실제로 존재하는가.
3. **Handoff 정합성** — Thread가 내는 보고 형식과 다음 Thread가 기대하는 입력이 일치하는가.
4. **Dry run** — 실행하지 않고도 전체 흐름이 막힘 없이 이어지는가.

## 1. Trigger 검증

각 중요 스킬에 should-trigger / should-not-trigger 예시를 두고 점검한다.

```text
should-trigger:
  - "이 코드베이스 API 문서 만들어줘"
  - "endpoint 설명 생성해줘"
should-not-trigger:
  - "이 코드 리뷰해줘"        (review 스킬의 영역)
  - "테스트 짜줘"             (test 스킬의 영역)
```

겹치는 영역이 있으면 두 스킬의 `description`이 서로의 경계를 명시해야 한다.

## 2. 구조 정합성 (가장 흔한 실패 지점)

다음을 기계적으로 확인한다.

- `AGENTS.md`가 참조하는 모든 스킬/역할이 존재하는가.
- Orchestrator 스킬이 참조하는 모든 agent file이 존재하는가.
- 각 SKILL.md가 참조하는 `references/`, `templates/`, `scripts/` 파일이 존재하는가.
- Thread brief의 내용과 role file의 책임이 어긋나지 않는가.

확인 예:

```bash
# 참조하는 reference 파일이 모두 있는지
grep -ro "references/[a-z0-9-]*\.md" .agents/skills | sort -u
# 위 목록의 각 파일이 실제 존재하는지 대조
```

> 이 단계는 하네스가 스스로 만들어 낼 수 있는 drift(존재하지 않는 파일 참조)를 잡는다. 반드시 통과시킨다.

## 3. Handoff 정합성

Thread A가 내는 report와 Thread B가 받는 brief를 나란히 놓고 확인한다.

- A의 `handoff report` 필드가 B가 기대하는 입력을 모두 포함하는가.
- `_workspace/` 경로가 양쪽에서 동일한가(예: A는 `03_thread_reports/research.md`에 쓰고 B는 같은 경로를 읽는가).
- Orchestrator의 merge rule이 각 report 형식을 병합할 수 있는가.

## 4. Dry run

실제 실행 없이 시나리오를 글로 따라간다.

```text
입력 예시 → Orchestrator가 어떤 brief를 만드나
         → 어떤 Agent Thread가 병렬로 도나
         → 각 Thread가 무엇을 _workspace/에 남기나
         → 어느 phase gate에서 멈추나
         → Orchestrator가 무엇을 merge하나
         → 최종 산출물은 무엇인가
```

막히는 지점(받을 입력이 없는 Thread, 병합 불가한 report, 누락된 gate)을 기록하고 교정한다.

## With-skill vs Without-skill 비교 (선택)

스킬의 효과가 의심되면, 같은 요청을 스킬 있이/없이 처리한 결과를 비교한다.

- 일관성: 매번 같은 구조의 산출물이 나오는가.
- 완전성: 빠뜨리는 단계가 줄었는가.
- handoff: 다음 Thread가 바로 쓸 수 있는 형태인가.

## Codex 자동화로 검증 보조

read-only 검증은 `codex exec`로 비대화형 처리할 수 있다.

```bash
codex exec --sandbox read-only \
  --output-last-message _workspace/03_thread_reports/structure-audit.md \
  "Check that every file referenced under .agents/skills exists. List missing references."
```

## 검증 통과 기준

- [ ] 참조된 agent file이 모두 존재
- [ ] 참조된 skill·reference·template 파일이 모두 존재
- [ ] Orchestrator에 thread roster와 phase gate가 있음
- [ ] 모든 agent에 thread brief와 report 형식이 있음
- [ ] `_workspace/01_thread_board.md`가 phase·owner·status·input·output을 추적
- [ ] Claude-only 파일/명령이 생성되지 않음
- [ ] 최종 답변에 붙여넣기용 prompt 포함
- [ ] 간단한 dry run이 문서화됨
