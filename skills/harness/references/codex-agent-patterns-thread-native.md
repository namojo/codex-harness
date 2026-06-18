# Codex Thread-Native Agent Patterns

기존 Harness의 여섯 가지 팀 아키텍처 패턴을 Codex Thread 구조로 재해석한다.

## 1. Pipeline

순차 phase 구조. 각 phase는 하나의 Thread 또는 하나의 Skill이 될 수 있다.

```text
Orchestrator
  -> Planner Thread
  -> Builder Thread
  -> Reviewer Thread
  -> Packager Thread
```

사용 조건:

- 앞 phase의 결과가 다음 phase의 입력이다.
- gate를 명확히 두고 싶다.
- workflow가 선형이다.

## 2. Fan-out/Fan-in

독립 작업을 병렬로 실행한 뒤 종합한다.

```text
                 -> Research A Thread -
Orchestrator     -> Research B Thread - -> Merge / Orchestrator
                 -> Research C Thread -
```

사용 조건:

- 여러 관점의 리서치
- 서로 다른 리뷰 기준
- 분리 가능한 구현 범위
- 병렬 작업으로 시간을 줄일 수 있음

## 3. Expert Pool

전문가 roster를 갖고 있다가 필요한 Thread만 시작한다.

```text
Security Thread     auth/payment/secrets가 관련될 때만
Performance Thread  latency/scale 이슈가 있을 때만
UX Thread           UI 변경이 있을 때만
Docs Thread         public behavior 변경이 있을 때만
```

사용 조건:

- 모든 전문가를 매번 부르면 낭비다.
- 요청마다 필요한 전문성이 다르다.

## 4. Producer-Reviewer

작성/구현 담당과 평가 담당의 맥락을 분리한다.

```text
Builder Thread -> Reviewer Thread -> Orchestrator merge
```

사용 조건:

- 독립적인 판단이 중요하다.
- 작성자가 자기 결과를 과신할 위험이 있다.
- 품질 검토가 반복적으로 필요하다.

## 5. Supervisor

Orchestrator Thread가 탐색하면서 필요한 brief를 동적으로 만든다.

```text
Orchestrator가 프로젝트를 살펴봄
  -> Task A Thread 생성
  -> Task B Thread 생성
  -> Review Thread 생성
  -> merge
```

사용 조건:

- 처음부터 task가 명확하지 않다.
- 탐색 중 새 subtasks가 생긴다.
- 오케스트레이터의 판단이 중요하다.

## 6. Hierarchical Delegation

상위 Orchestrator가 하위 Orchestrator Thread에 영역을 위임한다.

```text
Top Orchestrator
  -> Backend Orchestrator
      -> API Thread
      -> DB Thread
  -> Frontend Orchestrator
      -> UI Thread
      -> State Thread
```

사용 조건:

- 도메인이 매우 크다.
- 하위 영역이 자연스럽게 나뉜다.
- flat team으로는 조율 비용이 너무 크다.

주의: 대부분의 프로젝트에서는 과하다. 가능하면 더 단순한 구조를 먼저 선택한다.

## 역할 분리 기준

다음 중 하나 이상이면 별도 Agent Thread를 만든다.

- 전문성이 다르다.
- 병렬 실행 가능하다.
- 맥락 분리가 필요하다.
- 재사용할 역할이다.
- 독립 리뷰가 필요하다.
- write scope가 다르다.
- tool/sandbox profile이 다르다.

다음 경우에는 역할을 합친다.

- 산출물이 항상 함께 소비된다.
- 같은 context와 checklist를 사용한다.
- 조율 비용이 작업 비용보다 크다.

> **단, 합친다 ≠ 얕게 만든다.** 역할을 합쳐 수를 줄이더라도, 합쳐진 역할은 두 영역의 전문가 판단 기준을 모두 담아야 한다. 역할 수를 줄이는 것이 깊이를 줄이는 핑계가 되어선 안 된다. 전문성 요건은 `references/codex-expertise-and-quality.md`를 따른다.

## Thread 충돌 정책

같은 파일을 동시에 수정하지 않도록 한다.

구현 작업에서는:

- file scope를 겹치지 않게 배정한다.
- 필요하면 branch/worktree를 사용한다.
- 최종 통합은 Orchestrator가 맡는다.
- reviewer thread는 가능하면 read-only로 둔다.
