# Example: Newsletter Thread-Orchestrated Harness

## Architecture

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
  Phase 4 parallel:
    -> writing Thread
    -> image Thread
  Phase 5:
    -> packaging Thread
```

## Orchestrator Rule

Orchestrator Thread는 직접 리서치하거나 글을 쓰지 않는다.  
역할은 brief, gate, merge, continuation decision이다.

## Agent Threads

| Thread | Role | Output |
| --- | --- | --- |
| research-ai-news | AI 뉴스 리서처 | `_workspace/03_thread_reports/research-ai-news.md` |
| research-display-impact | 도메인 영향 리서처 | `_workspace/03_thread_reports/research-display-impact.md` |
| research-tools | 도구 업데이트 리서처 | `_workspace/03_thread_reports/research-tools.md` |
| factcheck | 회의적인 검증자 | `_workspace/03_thread_reports/factcheck.md` |
| outline | 구조 설계자 | `_workspace/03_thread_reports/outline.md` |
| writing | 뉴스레터 작성자 | `_workspace/03_thread_reports/writing.md` |
| image | 시각 콘셉트 기획자 | `_workspace/03_thread_reports/image.md` |
| packaging | HTML/PDF 패키저 | `_workspace/03_thread_reports/packaging.md` |

## Gate Rule

이전 phase의 필수 report가 `done`이거나 명시적으로 `partial` 수용되기 전에는 다음 phase를 시작하지 않는다.

## Thread Brief 예시

```markdown
# Thread Brief: research-ai-news

너는 AI 뉴스 리서치 담당 Agent Thread다.

## Mission

이번 뉴스레터에 포함할 AI 업계 주요 뉴스를 조사한다.

## Boundaries

- display impact 분석은 하지 않는다.
- newsletter 본문 작성은 하지 않는다.
- 출처 없는 사실을 단정하지 않는다.

## Output

`_workspace/03_thread_reports/research-ai-news.md`에 handoff report를 작성한다.

완료 시 `THREAD_DONE: research-ai-news`라고 보고한다.
```
