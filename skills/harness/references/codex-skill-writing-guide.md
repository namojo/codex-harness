# Codex Skill Writing Guide

Thread-Native Harness에서 만드는 모든 스킬은 "어떻게 일하는가"를 정의하는 재사용 패키지다. 이 가이드는 Phase 5(스킬 생성)와 Phase 6(오케스트레이터 스킬 생성)에서 따른다.

## 스킬이란

스킬은 하나의 Thread가 특정 작업을 **반복 가능하고 일관되게** 수행하도록 돕는 문서다. 역할(`.agents/agents/<role>.md`)이 "누가"라면, 스킬(`.agents/skills/<skill>/SKILL.md`)은 "어떻게"다.

```text
.agents/skills/<skill-name>/
  SKILL.md          # 본체: 언제·무엇을·어떻게
  references/       # 긴 배경 자료 (필요할 때만 읽는다)
  templates/        # 반복 양식
  scripts/          # 자동화 코드
```

## frontmatter

모든 SKILL.md는 frontmatter로 시작한다.

```yaml
---
name: <skill-name>
description: <언제 trigger되는지 + 무엇을 하는지. 트리거 표현을 구체적으로 나열한다.>
---
```

`description`은 스킬이 호출될지를 결정하는 가장 중요한 줄이다. "무엇을 한다"만 쓰지 말고 **언제 발동해야 하는지**를 사용자 표현 중심으로 적는다.

- 약함: `"문서를 생성한다."`
- 강함: `"API 문서가 필요할 때 사용. '문서 만들어줘', 'API 문서화', 'endpoint 설명 생성' 요청 시 발동. 단, 코드 리뷰나 테스트 작성은 이 스킬의 범위가 아니다."`

## 본문 구조

본문은 가능하면 500줄 이하로 유지한다. 길어지면 `references/`로 분리한다.

권장 섹션:

1. **역할 한 줄 선언** — 이 스킬이 무엇을 하는 사람인지.
2. **언제 사용/비사용** — should-trigger / should-not-trigger.
3. **입력과 출력** — 무엇을 받고 무엇을 남기는지(`_workspace/` 경로 포함).
4. **작업 절차** — 번호가 매겨진 단계.
5. **품질 기준** — 완료로 인정하는 조건.
6. **handoff 형식** — 다음 Thread에 넘길 보고 형식(`templates/` 참조).

## Progressive Disclosure

맥락은 비싸다. 한 번에 다 읽히지 말고 단계적으로 노출한다.

- SKILL.md 본문에는 **항상 필요한 핵심**만 둔다.
- 긴 표준·예시·배경은 `references/`에 두고 "필요할 때 읽어라"라고 가리킨다.
- 반복 양식은 `templates/`, 실행 코드는 `scripts/`로 뺀다.

본문에서 참조할 때는 경로를 명시한다.

```text
자세한 트리거 검증은 references/<name>.md를 참고한다.
```

## Thread-Native Harness가 최소로 만드는 스킬

1. **`<domain>-orchestrator`** — Orchestrator Thread 스킬(Phase 6 참조). 반드시 있어야 한다.
2. **반복 specialist method별 domain work skill** — 예: `research`, `draft`, `review`, `package`.
3. **`thread-reporting`** — handoff 품질이 중요할 때, 표준 보고 형식을 강제하는 스킬.

## 스킬과 역할의 책임 분리

- 역할 파일은 경계·권한·escalation을 정의한다.
- 스킬은 작업 방법·절차·품질 기준을 정의한다.
- 같은 내용을 양쪽에 중복해서 쓰지 않는다. 중복은 drift의 원인이다.

## 흔한 실수

| 실수 | 결과 | 교정 |
| --- | --- | --- |
| `description`이 "무엇"만 설명 | 스킬이 발동하지 않음 | 트리거 표현을 나열 |
| 본문이 1000줄 | 맥락 오염, 핵심 희석 | `references/`로 분리 |
| 역할과 스킬에 같은 절차 중복 | 수정 시 불일치 | 한 곳에만 두고 참조 |
| handoff 형식이 없음 | merge 불가 | `templates/`로 표준화 |
| 존재하지 않는 파일 참조 | Phase 10 검증 실패 | 참조 전 파일 생성 |

## 작성 후 자가 점검

- [ ] frontmatter `name`, `description` 존재
- [ ] `description`에 트리거 표현 포함
- [ ] should-trigger / should-not-trigger 예시(중요 스킬)
- [ ] 본문 500줄 이하 또는 분리 완료
- [ ] 입력·출력에 `_workspace/` 경로 명시
- [ ] handoff 형식이 `templates/`와 일치
- [ ] 참조한 모든 파일이 실제로 존재
