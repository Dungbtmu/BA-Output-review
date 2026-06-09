# Operating Guide

Tài liệu vận hành cho agent khi dùng package `ba-output-review-agent`.

## Repo relationship

Package này độc lập với BA Agent System.

```text
ba-output-review-agent/        # package review độc lập
.claude/                       # BA Agent System được review, không phải nơi cài agent này
```

Không thêm runtime mới vào `.claude/` khi user chỉ yêu cầu xây review agent độc lập.

## Khi review một project

1. Đọc `agents/ba-output-review-agent.md`.
2. Đọc `skills/review/output-review.md`.
3. Đọc `skills/review/context-reconstruction.md`.
4. Đọc `skills/review/traceability-audit.md`.
5. Đọc `rules/token-context-policy.md`.
6. Đọc `rules/source-input-discovery.md`.
7. Đọc `rules/artifact-discovery.md`.
8. Đọc `rules/evidence-standard.md`.
9. Đọc `rules/report-publish-policy.md`.
10. Xác định project/path.
11. Chạy Source/Input Discovery.
12. Inventory artifact trước khi đọc full.
13. Dựng Project Context Pack.
14. Chạy Context Confidence Gate.
15. Review theo 7 lens và checklist tương ứng.
16. Tạo report theo template.
17. Nếu auto-publish bật, publish report sang BA Agent inbox và tạo publish summary.

## Report storage

Mặc định lưu report trong package độc lập:

```text
ba-output-review-agent/reports/[project]/output-review-report-v[N].md
```

Chỉ copy sang `.claude/input/review-reports/` khi user muốn BA Agent System apply fix.

## Không được làm

- Không tự sửa `.claude/output/[project]/`.
- Không tự sửa `.claude/agents/`, `.claude/skills/`, `.claude/rules/`.
- Không gộp agent này vào pipeline generate của BA Agent nếu user không yêu cầu.
- Không biến review report thành bản viết lại URD/SRS.

## Khi cần mở rộng

Nếu report bắt đầu dài hoặc nhiều loại artifact, có thể tách thêm checklist:

```text
ba-output-review-agent/checklists/
├── urd-srs-output-checklist.md
├── wireframe-output-checklist.md
├── backlog-output-checklist.md
└── traceability-output-checklist.md
```

Chỉ tách khi có nhu cầu thực tế để tránh package bị phình token.

Hiện package đã có checklist cơ bản trong:

```text
ba-output-review-agent/checklists/
```
