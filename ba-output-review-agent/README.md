# BA Output Review Agent

Package độc lập để review chất lượng toàn bộ output do BA Agent System tạo ra.

Agent này **không nằm trong pipeline tạo tài liệu** của BA Agent, không sửa artifact và không thay thế `ba-qa-agent`. Nó đóng vai trò reviewer độc lập, giống một BA Lead/External Auditor đọc lại toàn bộ hồ sơ dự án và đưa ra nhận xét có evidence, impact và phạm vi sửa cụ thể.

## Mục tiêu

- Review toàn bộ output trong `.claude/output/[project]/`.
- Tự dựng lại context dự án trước khi nhận xét.
- Kiểm tra chất lượng nghiệp vụ, completeness, consistency, traceability, dev/test readiness và handoff readiness.
- Tạo review report có comment chất lượng, có thể chuyển cho agent fix xử lý.
- Tiết kiệm token bằng review mode, artifact inventory và đọc full file theo nhu cầu.

## Cấu trúc package

```text
ba-output-review-agent/
├── README.md
├── agents/
│   └── ba-output-review-agent.md
├── skills/
│   └── review/
│       ├── output-review.md
│       ├── context-reconstruction.md
│       └── traceability-audit.md
├── templates/
│   ├── output-review-report-template.md
│   ├── project-context-pack-template.md
│   └── publish-summary-template.md
├── rules/
│   ├── token-context-policy.md
│   ├── source-input-discovery.md
│   ├── artifact-discovery.md
│   ├── evidence-standard.md
│   └── report-publish-policy.md
├── checklists/
│   ├── urd-srs-checklist.md
│   ├── wireframe-checklist.md
│   ├── backlog-checklist.md
│   ├── solution-checklist.md
│   ├── traceability-checklist.md
│   └── process-summary-checklist.md
├── examples/
│   └── sample-output-review-report.md
└── docs/
    └── operating-guide.md
```

## Cách dùng trong repo BA Agent

Khi cần review một project:

```text
Dùng ba-output-review-agent review toàn bộ output project cvm ở .claude/output/cvm, mode FULL_PROJECT_REVIEW.
```

Hoặc review nhanh:

```text
Dùng ba-output-review-agent quick audit project cdp-tct.
```

Hoặc review delta:

```text
Dùng ba-output-review-agent delta review giữa urd-srs-v2.md và urd-srs-v3.md của project cvm.
```

## Review modes

| Mode | Khi dùng | Token strategy |
|---|---|---|
| `QUICK_AUDIT` | Soát lỗi lớn trước khi gửi BA/PO đọc nhanh | Đọc inventory + latest core docs |
| `FULL_PROJECT_REVIEW` | Audit toàn bộ project trước handoff | Đọc context pack + core artifacts + supporting theo dấu hiệu |
| `DELTA_REVIEW` | Review version mới sau khi sửa | Chỉ đọc diff/section thay đổi và các artifact liên quan |
| `FINAL_HANDOFF_GATE` | Chốt có sẵn sàng bàn giao không | Chỉ kiểm tra blockers và handoff readiness |

## Context-first review

Với `FULL_PROJECT_REVIEW`, agent bắt buộc dựng `Project Context Pack` trước khi viết finding. Context Pack giúp reviewer nắm:

- bài toán nghiệp vụ
- actor/stakeholder
- scope/out of scope
- core flows
- business rules
- permission map
- function/use case/screen map
- assumptions/open questions
- context confidence

Nếu context confidence `LOW`, agent không được review sâu theo kiểu khẳng định; phải báo thiếu context hoặc yêu cầu bổ sung artifact.

Trước Context Pack, agent bắt buộc chạy `Source/Input Discovery` để tìm PRD/BRD/raw note/PO input hoặc source derived. Nếu source coverage `LOW`, agent không được kết luận chắc về business correctness.

## Output mặc định

```text
ba-output-review-agent/reports/[project]/output-review-report-v[N].md
```

Nếu muốn bridge về BA Agent để fix, report được publish sang:

```text
{target.repo_path}/.claude/input/review-reports/output-review-[project]-v[N].md
```

Nếu `auto_publish_to_ba_agent = true`, agent sẽ tự publish report và tạo summary tại:

```text
ba-output-review-agent/reports/[project]/publish-summary-v[N].md
```

Agent chỉ publish report, không tự sửa output và không tự gọi BA Agent fix.

## Nguyên tắc quan trọng

- Không rewrite artifact.
- Không tự sửa file dự án.
- Không bịa nghiệp vụ để lấp gap.
- Không review API/DB/infrastructure trừ khi artifact tự đưa vào và có mâu thuẫn nghiệp vụ.
- Mỗi finding phải có `Evidence`, `Impact`, `Recommendation`, `Suggested Fix Scope`.
- Comment phải giúp BA/PO/Dev/Tester hành động được, không viết nhận xét chung chung.
