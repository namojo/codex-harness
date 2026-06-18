# Example: Newsletter Thread-Orchestrated Harness

## Architecture

Fan-out/Fan-in + Pipeline Gates.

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

## Orchestrator rule

The Orchestrator Thread does not research or write. It briefs, gates, merges, and asks for continuation.

## Agent threads

| Thread | Role | Output |
| --- | --- | --- |
| research-ai-news | AI news researcher | `_workspace/03_thread_reports/research-ai-news.md` |
| research-display-impact | domain impact researcher | `_workspace/03_thread_reports/research-display-impact.md` |
| research-tools | tool update researcher | `_workspace/03_thread_reports/research-tools.md` |
| factcheck | skeptical verifier | `_workspace/03_thread_reports/factcheck.md` |
| outline | structure planner | `_workspace/03_thread_reports/outline.md` |
| writing | newsletter writer | `_workspace/03_thread_reports/writing.md` |
| image | visual concept planner | `_workspace/03_thread_reports/image.md` |
| packaging | HTML/PDF packager | `_workspace/03_thread_reports/packaging.md` |

## Gate rule

A phase cannot start until the required reports from the previous phase are done or explicitly accepted as partial.
