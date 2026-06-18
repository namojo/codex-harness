# Codex Thread-Native Architecture

## 핵심 명제

Codex Thread는 하나의 **전문 에이전트 작업실**로 사용할 수 있다.

Claude Harness에서는 agent team runtime이 agent 생성과 메시지 전달을 담당한다.  
Codex에서는 앱/채팅 워크플로에서 가장 자연스러운 병렬 경계가 **Thread**다.

Thread는 다음 특성을 가진다.

- 독립된 맥락을 유지한다.
- 안정적인 역할을 부여할 수 있다.
- 나중에 다시 이어서 작업할 수 있다.
- 다른 Thread와 병렬로 진행할 수 있다.
- Orchestrator Thread에 완료 보고를 전달할 수 있다.

따라서 Codex Harness는 **Thread-Orchestrated Harness**로 설계하는 것이 자연스럽다.

## 런타임 계층

```text
Layer 0: 사용자 목표
Layer 1: Orchestrator Thread
Layer 2: Agent Threads
Layer 3: 각 Thread에서 사용하는 Skills
Layer 4: _workspace 기반 handoff files
Layer 5: 선택적 codex exec / subagents / hooks / MCP
```

## Thread 종류

### 1. Orchestrator Thread

담당:

- 도메인 요구사항 정리
- 작업 분해
- phase gate 관리
- thread brief 작성
- report merge
- 충돌 처리
- 최종 산출물 전달
- harness evolution

일반적으로 직접 담당하지 않는 것:

- 원자료 조사
- 전체 구현
- 전체 리뷰
- 긴 산출물 작성

### 2. Agent Thread

특정 전문 영역만 담당한다.

예시:

- 특정 관점의 리서치
- 구현 범위 일부
- 리뷰 차원 하나
- 작성 단계
- 패키징 단계
- 도메인 분석

각 Agent Thread는 **thread brief**를 받고 **handoff report**를 반환한다.

### 3. Subagent-in-Thread

Codex host가 subagent를 지원할 때, Agent Thread 내부에서 더 작은 bounded subtask를 맡길 수 있다.  
하지만 durable한 실행 단위는 여전히 Thread다.

### 4. Exec Worker

반복적이거나 비대화형으로 처리 가능한 작업은 다음처럼 `codex exec`를 사용할 수 있다.

```bash
codex exec --sandbox read-only --output-last-message _workspace/03_thread_reports/reviewer.md "<prompt>"
```

사용 예:

- 독립적인 second opinion
- read-only audit
- 구조화 추출
- 반복 검사
- background job

## Thread가 Harness에 주는 이점

Thread-Native Harness는 단일 Codex 세션의 세 가지 문제를 줄인다.

1. **맥락 오염**: writer, reviewer, researcher, implementer 지시가 섞이는 문제.
2. **전문 역할의 비영속성**: 역할 prompt가 일회성 대화에만 남는 문제.
3. **병렬성 부족**: 하나의 긴 대화가 독립 작업을 순차화하는 문제.

Thread 분리는 다음을 가능하게 한다.

- 역할별 독립 context
- 재사용 가능한 thread identity
- 이어서 작업하기 쉬움
- 명확한 handoff
- 담당자별 진행 상황 가시화

## Thread 생성 판단 기준

다음 중 하나 이상이면 별도 Agent Thread를 만든다.

- 독립적으로 실행 가능한 작업이다.
- 판단 기준이 다른 역할이 필요하다.
- 맥락이 길거나 노이즈가 많다.
- 같은 역할을 반복 사용할 가능성이 높다.
- 독립 리뷰가 중요하다.
- 사용자가 multi-thread 또는 multi-agent를 명시했다.

다음 경우에는 별도 Thread를 만들지 않는다.

- 한두 턴 안에 끝나는 작은 작업이다.
- specialist가 Orchestrator의 말을 반복할 뿐이다.
- 산출물이 너무 강하게 결합되어 있다.
- 조율 비용이 작업 비용보다 크다.
