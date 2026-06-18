# 예시: 뉴스레터 Thread-Orchestrated Harness

## 아키텍처

Fan-out/Fan-in + Pipeline Gates 구조다.

```text
Orchestrator Thread
  Phase 1 parallel:
    -> research-ai-news Thread
    -> research-display-impact Thread
    -> research-tools Thread
  Phase 2:
    -> factcheck Thread
  Phase 3:
    -> outline Thread
  Phase 4:
    -> writing Thread            (본문 확정)
  Phase 5:
    -> image Thread              (확정된 본문에 근거해 이미지 생성)
    -> image-review Thread       (생성 이미지를 본문과 대조해 적합성 판정)
  Phase 6:
    -> packaging Thread
```

> **이미지는 writing 다음이다(병렬 아님).** 이전 설계는 writing과 image를 Phase 4에서 병렬로 돌렸는데, 본문이 없는 상태에서 만든 이미지는 내용에 근거하지 못해 무의미·장식적 결과가 나온다. 이미지 Thread는 확정된 본문(`writing.md`)이 `done`이 된 뒤 실행하고, 별도 review Thread가 적합성을 판정한 뒤에만 삽입한다.

## Orchestrator 규칙

Orchestrator Thread는 직접 리서치하거나 글을 쓰지 않는다.  
역할은 brief, gate, merge, continuation decision이다. 모든 산출물은 한국어로 작성한다.

## Agent Threads

| Thread | 역할 | 산출물 |
| --- | --- | --- |
| research-ai-news | AI 뉴스 리서처 | `_workspace/03_thread_reports/research-ai-news.md` |
| research-display-impact | 도메인 영향 리서처 | `_workspace/03_thread_reports/research-display-impact.md` |
| research-tools | 도구 업데이트 리서처 | `_workspace/03_thread_reports/research-tools.md` |
| factcheck | 회의적인 검증자 | `_workspace/03_thread_reports/factcheck.md` |
| outline | 구조 설계자 | `_workspace/03_thread_reports/outline.md` |
| writing | 뉴스레터 작성자 | `_workspace/03_thread_reports/writing.md` |
| image | 시각 콘셉트 기획자 + 이미지 생성 | `_workspace/03_thread_reports/image.md` |
| image-review | 이미지 적합성·정확성 검수자(독립) | `_workspace/03_thread_reports/image-review.md` |
| packaging | HTML/PDF 패키저 | `_workspace/03_thread_reports/packaging.md` |

## 게이트 규칙

이전 phase의 필수 report가 `done`이거나 명시적으로 `partial` 수용되기 전에는 다음 phase를 시작하지 않는다.

`done` 판정은 채팅 메시지가 아니라 파일로 한다: `_workspace/03_thread_reports/<thread>.done` marker가 있고, report 마지막 줄이 `THREAD_DONE: <thread>`이며, 본문이 형식을 갖춘 경우에만 `done`이다. Orchestrator는 매 게이트마다 `_workspace/`를 다시 읽어 확인한다(자세한 규약은 `references/codex-thread-orchestration-protocol.md`의 "완료 감지" 절).

## 이미지 게이트 규칙

- image Thread는 `writing.md`가 `done`이 된 뒤에만 시작한다.
- 각 이미지는 {대상 섹션, 전달할 단 하나의 핵심 메시지, 포함/금지 요소, 스타일}을 명시한 계약에 따라 만든다. 날조된 수치·차트·로고·미검증 텍스트는 금지한다.
- image-review Thread(독립)가 각 이미지를 해당 섹션 본문과 대조해 관련성·정확성·정보성·톤을 판정한다. 미달이면 반려한다.
- 의미 있는 이미지를 만들 수 없는 섹션은 "이미지 없음"으로 둔다. 약한 이미지를 넣지 않는다.

## Thread Brief 예시

```markdown
# Thread Brief: research-ai-news

너는 AI 뉴스 리서치 담당 Agent Thread다.

## 미션

이번 뉴스레터에 포함할 AI 업계 주요 뉴스를 조사한다.

## 경계

- display impact 분석은 하지 않는다.
- newsletter 본문 작성은 하지 않는다.
- 출처 없는 사실을 단정하지 않는다.

## 출력

`_workspace/03_thread_reports/research-ai-news.md`에 handoff report를 한국어로 작성한다.

## 완료 계약

1. report를 끝까지 쓴다.
2. report 마지막 줄을 `THREAD_DONE: research-ai-news`로 둔다.
3. 마지막으로 빈 파일 `_workspace/03_thread_reports/research-ai-news.done`를 만든다.
4. 채팅에도 `THREAD_DONE: research-ai-news`를 출력한다.
```

## 이미지 Thread Brief 예시

```markdown
# Thread Brief: image

너는 뉴스레터 이미지 생성 담당 Agent Thread다.

## 미션

확정된 본문 `_workspace/03_thread_reports/writing.md`를 읽고, 본문에 근거한 이미지를 생성한다.

## 이미지 계약 (이미지 1장마다)

- 대상 섹션 / 삽입 위치
- 이 이미지가 전달할 **단 하나의 핵심 메시지**
- 반드시 포함할 요소 / 절대 넣지 말 것(날조 수치·차트·로고·미검증 텍스트 금지)
- 스타일·톤
- 이 이미지가 왜 필요한가(적합성 근거). 근거를 댈 수 없으면 만들지 않는다.

## 경계

- 본문에 없는 내용을 이미지로 지어내지 않는다.
- 장식 목적의 일반 이미지(generic stock 느낌)는 만들지 않는다.
- 의미 있는 이미지가 불가능한 섹션은 "이미지 없음"으로 보고한다.

## 출력

`_workspace/03_thread_reports/image.md`에 이미지별 {경로, 대상 섹션, 핵심 메시지, 적합성 근거}를 한국어로 정리한다.
완료 계약: report 작성 → 마지막 줄 `THREAD_DONE: image` → `image.done` 생성.
```

## 이미지 검수 Thread Brief 예시

```markdown
# Thread Brief: image-review

너는 이미지 적합성·정확성 독립 검수자 Agent Thread다(이미지를 만든 사람이 아니다).

## 미션

`image.md`의 각 이미지를 해당 섹션 본문(`writing.md`)과 대조해 판정한다.

## 판정 루브릭 (이미지마다 통과/반려)

- 관련 있는가 — 대상 섹션의 핵심 메시지를 실제로 전달하는가
- 정확한가 — 본문과 모순되거나 오해를 부르지 않는가
- 정보를 더하는가 — 단순 장식이 아니라 이해를 돕는가
- 톤에 맞는가

하나라도 미달이면 **반려**하고 사유를 적는다. 반려된 이미지는 삽입하지 않으며, 의미 있는 대안이 없으면 "이미지 없음"을 권고한다.

## 출력

`_workspace/03_thread_reports/image-review.md`에 이미지별 {판정, 사유, 권고}를 한국어로 정리한다.
완료 계약: report 작성 → 마지막 줄 `THREAD_DONE: image-review` → `image-review.done` 생성.
```
