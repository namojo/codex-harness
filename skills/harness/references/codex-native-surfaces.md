# Codex-Native Surfaces

이 문서는 Codex Harness가 사용해야 하는 Codex 고유 표면을 설명한다.

중요한 점은 `.claude/`를 `.agents/`로 단순 치환하는 것이 아니다. Codex의 장점은 다음 표면을 조합하는 데 있다.

- **Codex Threads**
- **sandbox / approval policy**
- **`config.toml` profiles**
- **비대화형 `codex exec` 자동화**
- **MCP registration**
- **AGENTS.md 계층**
- **선택적 hooks / subagents**

Thread-Native Edition에서 interactive spine은 다음이다.

```text
Orchestrator Thread + Agent Threads + _workspace handoff
```

Automation spine은 다음이다.

```text
_workspace + codex exec + profiles + hooks + MCP
```

## 1. Codex Threads as Interactive Runtime

Codex Thread는 Codex App 또는 ChatGPT 스타일 workflow에서 multi-agent runtime에 가장 가까운 실행 단위다.

다음 경우 Thread를 durable specialist room으로 다룬다.

- 독립 맥락이 필요하다.
- 역할별 판단 기준이 다르다.
- 병렬 실행이 가능하다.
- 같은 specialist 역할을 반복 사용할 것이다.
- 독립 리뷰가 중요하다.
- 사용자가 multi-thread 또는 multi-agent를 명시했다.

권장 매핑:

| Harness 개념 | Codex Thread-Native 매핑 |
| --- | --- |
| Orchestrator agent | Orchestrator Thread |
| Specialist agent | Agent Thread + `.agents/agents/<role>.md` |
| Message protocol | Thread brief + handoff report |
| Team state | `_workspace/01_thread_board.md` |
| Shared memory | `_workspace/` reports and decisions |
| Parallel execution | 여러 Codex Threads 또는 `codex exec` workers |

Orchestrator Thread는 전문 작업을 직접 수행하기보다, 분해·brief·gate·merge·evolve를 맡는다.

## 2. Sandbox & Approval

Codex에서는 safety rule을 문장으로만 쓰지 말고 정책으로 강제해야 한다.

| 모드 | 표면 | 제어 |
| --- | --- | --- |
| interactive `codex` | `--ask-for-approval <untrusted|on-request|never>` | 사람이 승인 |
| non-interactive `codex exec` | approval 없음 | `--sandbox`가 안전 경계 |

`codex exec`는 prompt를 띄워 승인받지 않는다. 자동화 단계의 안전 경계는 sandbox다.

| `--sandbox` | 사용 |
| --- | --- |
| `read-only` | 분석, 리뷰, 검증. 자동 호출 기본값. |
| `workspace-write` | 제한된 patch generation |
| `danger-full-access` | 사용자가 명시하고 격리된 환경일 때만 |

Harness rule:

> 민감 정보나 write boundary가 있으면, AGENTS.md의 설명만이 아니라 sandbox level과 write scope로 반영한다.

## 3. config.toml Profiles

`~/.codex/config.toml`의 `[profiles.<name>]`은 반복 역할의 model, sandbox, reasoning effort를 묶는다.

```toml
model = "gpt-5.5"

[profiles.review]
model = "gpt-5.5"
model_reasoning_effort = "high"
sandbox_mode = "read-only"

[profiles.patch]
model = "gpt-5.5"
sandbox_mode = "workspace-write"
```

사용 예:

```bash
codex exec -p review "review the diff on this branch for boundary mismatches"
codex exec -p patch  "add the missing 401 test in tests/integration and make it pass"
```

Harness mapping:

- `.agents/agents/<role>.md`는 역할과 책임을 정의한다.
- `config.toml` profile은 해당 역할의 실행 정책을 정의한다.

## 4. codex exec as Automation Spine

Thread-Native Harness에서 `codex exec`는 전체 orchestration model이 아니다.  
Thread orchestration을 보조하는 **automation spine**이다.

Codex Threads는 다음에 사용한다.

- 사람이 보는 조율
- 역할 정체성
- 독립 맥락
- handoff review

`codex exec`는 다음에 사용한다.

- 독립 second opinion
- read-only audit
- 구조화 추출
- batch review
- scheduled/CI-triggered check
- bounded patch generation

권장 패턴:

```bash
codex exec \
  --sandbox read-only \
  --output-last-message _workspace/03_thread_reports/reviewer.md \
  --skip-git-repo-check \
  "$(cat _workspace/02_thread_briefs/reviewer.md)"
```

핵심:

- `--output-last-message <file>`로 최종 응답만 artifact로 남긴다.
- `--json`은 event stream이 필요할 때 쓴다.
- `--output-schema <schema.json>`은 구조화된 최종 답변이 필요할 때 쓴다.
- 큰 context는 stdin으로 전달할 수 있다.
- 긴 실행은 `_workspace/`에 파일을 남기고 Orchestrator Thread가 나중에 읽게 한다.

## 5. MCP Registration

외부 도구가 필요한 역할은 MCP server로 등록한다.

```bash
codex mcp list
codex mcp add my-tool -- node mcp-server.js
codex mcp add web-tool --url https://mcp.example.com
codex mcp get my-tool --json
codex mcp remove my-tool
```

MCP 의존성은 `AGENTS.md`에 기록해 fresh checkout에서도 재현 가능하게 한다.

## 6. AGENTS.md Hierarchy

Codex는 `AGENTS.md`를 계층적으로 병합한다. root `AGENTS.md`와 하위 디렉터리의 `AGENTS.md`가 함께 적용되며, 가까운 파일이 우선한다.

권장:

- Root `AGENTS.md`: harness purpose, routing rule, thread orchestration rule, review guideline, safety/sandbox policy, change history.
- Scoped `AGENTS.md`: 특정 디렉터리 규칙.

`AGENTS.md`는 긴 prompt 저장소가 아니라 pointer여야 한다. 자세한 workflow는 `.agents/skills/`, durable role은 `.agents/agents/`에 둔다.

## 7. _workspace Conventions

Thread-Native Harness는 다음 구조를 사용한다.

```text
_workspace/
  00_requirements.md
  01_thread_board.md
  02_thread_briefs/
  03_thread_reports/
  04_merge_inputs/
  90_decisions.md
```

규칙:

- thread team에서는 `02_thread_briefs/<thread-name>.md`, `03_thread_reports/<thread-name>.md`를 선호한다.
- 최종 산출물만 사용자가 지정한 경로로 보낸다.
- 중간 산출물은 audit과 partial rerun을 위해 `_workspace/`에 남긴다.
- 실행 상태를 버전 관리할 의도가 없다면 `_workspace/`를 `.gitignore`에 추가한다.
