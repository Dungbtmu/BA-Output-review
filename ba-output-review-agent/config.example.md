# BA Output Review Agent Config Example

File mẫu cấu hình target review. Copy thành `config.local.md` nếu muốn dùng cố định cho một workspace.

```yaml
review_agent:
  language: vi
  default_mode: FULL_PROJECT_REVIEW
  report_root: ba-output-review-agent/reports
  auto_publish_to_ba_agent: true

target:
  name: ba-agent
  repo_path: /Users/buidung/Documents/workspace/aeh/eduecosystem/ba-agent
  output_root: .claude/output
  rules_root: .claude/rules
  input_root: .claude/input
  review_report_inbox: .claude/input/review-reports
  source_roots:
    - .claude/input
    - .claude/input/Draft
    - .claude/output/{project}/brainstorm
    - .claude/output/{project}/research
    - .claude/output/{project}/clarification
    - .claude/output/{project}/solution

review_defaults:
  read_latest_only: true
  require_source_discovery: true
  create_context_pack: true
  include_fix_handoff: true
  publish_after_review: true
  stop_on_missing_project: true
  stop_on_low_context_confidence: false

artifact_patterns:
  input: .claude/input/**/*.md
  source: .claude/output/{project}/{brainstorm,research,clarification,solution}/**/*.md
  urd_srs: urd/urd-srs-v*.md
  traceability: traceability-map.md
  process_summary: process-summary.md
  wireframe: wireframe/wireframe-v*.md
  backlog: backlog/backlog-v*.md
  solution: solution/*.md
  research: research/*.md
```

## Ghi chú

- Đây là file mẫu, không bắt buộc.
- Không ghi secrets hoặc thông tin nhạy cảm.
- Nếu không có config, agent vẫn tự resolve từ user prompt và artifact discovery rule.
