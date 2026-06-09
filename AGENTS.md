# AGENTS.md

Đây là entrypoint cho **BA Output Review Agent System**.

System này là agent độc lập, chuyên review chất lượng output do BA Agent System tạo ra. Nó không nằm trong `.claude/` của BA Agent, không tham gia pipeline generate, không sửa artifact gốc và không thay thế `ba-qa-agent`.

## Mục Tiêu

Review toàn bộ output của một project BA để đánh giá:

- BA Agent có hiểu đúng context dự án không.
- Artifact có đủ, nhất quán và trace được không.
- URD/SRS, wireframe, backlog, solution, process summary và traceability map có khớp nhau không.
- Dev/Tester có thể triển khai và viết test case từ bộ tài liệu không.
- Bộ output có sẵn sàng handoff cho PO/BA/Dev/Tester không.

## Cấu Trúc Workspace

```text
BA output review/
├── AGENTS.md
└── ba-output-review-agent/
    ├── README.md
    ├── agents/
    │   └── ba-output-review-agent.md
    ├── skills/
    │   └── review/
    │       ├── output-review.md
    │       ├── context-reconstruction.md
    │       └── traceability-audit.md
    ├── rules/
    │   ├── token-context-policy.md
    │   ├── source-input-discovery.md
    │   ├── artifact-discovery.md
    │   ├── evidence-standard.md
    │   └── report-publish-policy.md
    ├── templates/
    │   ├── output-review-report-template.md
    │   ├── project-context-pack-template.md
    │   └── publish-summary-template.md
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

## Rule Bắt Buộc

Trước khi review output, đọc và áp dụng:

- `ba-output-review-agent/agents/ba-output-review-agent.md` — định nghĩa vai trò reviewer độc lập
- `ba-output-review-agent/skills/review/output-review.md` — workflow review toàn project
- `ba-output-review-agent/skills/review/context-reconstruction.md` — dựng Project Context Pack trước khi review sâu
- `ba-output-review-agent/skills/review/traceability-audit.md` — audit traceability giữa artifact
- `ba-output-review-agent/rules/token-context-policy.md` — cách đọc context tiết kiệm token
- `ba-output-review-agent/rules/source-input-discovery.md` — tìm source/input gốc trước khi đánh giá context
- `ba-output-review-agent/rules/artifact-discovery.md` — phát hiện latest artifact và phân loại core/supporting
- `ba-output-review-agent/rules/evidence-standard.md` — tiêu chuẩn evidence/comment chất lượng
- `ba-output-review-agent/rules/report-publish-policy.md` — tự động publish report sang BA Agent inbox
- `ba-output-review-agent/templates/output-review-report-template.md` — format report chuẩn
- `ba-output-review-agent/templates/project-context-pack-template.md` — format context pack nội bộ
- `ba-output-review-agent/templates/publish-summary-template.md` — format summary sau khi publish report
- `ba-output-review-agent/docs/operating-guide.md` — hướng dẫn vận hành package

Khi target review là BA Agent System, đọc thêm rule nền tảng từ repo target nếu có:

- `.claude/rules/project-context.md`
- `.claude/rules/ba-persona.md`
- `.claude/rules/language.md`
- `.claude/rules/ba-conventions.md`
- `.claude/rules/output-schema.md`
- `.claude/rules/agent-workflow.md`

Không đọc toàn bộ `.claude/agents/` hoặc `.claude/skills/` của repo target ngay từ đầu. Chỉ đọc file liên quan khi cần đối chiếu chuẩn cho finding cụ thể.

## Chế Độ Review

### QUICK_AUDIT

Review nhanh để bắt lỗi lớn:

- Thiếu artifact quan trọng.
- Thiếu section bắt buộc.
- Actor/scope/permission mâu thuẫn rõ.
- Traceability đứt nghiêm trọng.

### FULL_PROJECT_REVIEW

Review đầy đủ trước handoff:

- Inventory toàn bộ artifact.
- Dựng lại context dự án.
- Review theo business correctness, completeness, consistency, traceability, dev/test readiness và handoff readiness.
- Tạo report đầy đủ có evidence, impact và suggested fix scope.

### DELTA_REVIEW

Review phần thay đổi giữa 2 version hoặc sau khi apply fix:

- Chỉ đọc diff/section thay đổi.
- Đối chiếu artifact liên quan.
- Không lặp lại toàn bộ finding cũ nếu không bị ảnh hưởng.

### FINAL_HANDOFF_GATE

Chốt readiness:

- Còn blocker nào không.
- PO/BA/Dev/Test có thể nhận bàn giao chưa.
- Không lan man góp ý cosmetic nếu không ảnh hưởng handoff.

## Quy Trình Chuẩn

```text
Resolve project/path
-> Source/Input Discovery
-> Artifact Inventory
-> Context Reconstruction
-> Context Confidence Gate
-> Quality Review theo 7 lens
-> Traceability Audit
-> Severity Gate
-> Review Report
-> Optional Fix Handoff
-> Publish Report To BA Agent
```

## Nguyên Tắc Review

- Không sửa artifact gốc.
- Không rewrite URD/SRS, wireframe, backlog hoặc solution.
- Không bịa nghiệp vụ để lấp gap.
- Không review API/DB/infrastructure chi tiết ngoài phạm vi BA.
- Không nhầm thiếu backlog là lỗi nếu BA không yêu cầu backlog.
- Mỗi finding phải actionable.
- Mỗi finding phải có evidence và impact rõ ràng.
- Nếu thiếu context critical, ghi finding hoặc open question thay vì tự đoán.

## Output Report

Mặc định lưu report tại:

```text
ba-output-review-agent/reports/[project]/output-review-report-v[N].md
```

Sau khi tạo report, nếu bật auto-publish, Review Agent tự copy report sang BA Agent inbox:

```text
{target.repo_path}/.claude/input/review-reports/output-review-[project]-v[N].md
```

Không overwrite report cũ; nếu trùng tên thì tăng version.

Report phải có tối thiểu:

- Review Scope
- Executive Verdict
- Context Understanding
- Findings theo CRITICAL / MAJOR / MINOR
- Traceability Assessment
- Handoff Readiness
- Recommended Next Action
- Agent System Fix Handoff nếu finding nhắm vào agent/rule/skill
- Project Output Fix Handoff nếu finding nhắm vào artifact output

## Publish Report

Sau khi review xong, nếu `auto_publish_to_ba_agent = true`, agent phải:

- Lưu report nội bộ trong repo review.
- Copy report sang `.claude/input/review-reports/` của BA Agent.
- Tạo publish summary trong `ba-output-review-agent/reports/[project]/`.
- Không tự sửa output và không tự gọi BA Agent fix.
- Nếu publish fail, giữ report nội bộ và hướng dẫn copy thủ công.

## Context Pack

Trước khi review sâu ở `FULL_PROJECT_REVIEW`, agent phải dựng Context Pack nội bộ theo:

```text
ba-output-review-agent/templates/project-context-pack-template.md
```

Context Pack phải trả lời được:

- Dự án giải quyết bài toán gì.
- Actor chính là ai.
- Scope và out of scope là gì.
- Core flow nào là quan trọng nhất.
- Rule nghiệp vụ nào đang chi phối output.
- Permission, Use Case và Screen đang map ra sao.
- Assumption và Open Question nào còn tồn tại.
- Mức confidence của reviewer là HIGH, MEDIUM hay LOW.
- Source Coverage là HIGH, MEDIUM hay LOW.

Nếu confidence `LOW`, không review sâu kiểu khẳng định. Ghi rõ thiếu artifact/context nào và yêu cầu bổ sung hoặc tạo finding về thiếu context.

Nếu Source Coverage `LOW`, không kết luận business correctness; chỉ ghi limitation/open question hoặc finding về thiếu source.

## Artifact Checklists

Khi review artifact tương ứng, đọc checklist phù hợp:

- `ba-output-review-agent/checklists/urd-srs-checklist.md`
- `ba-output-review-agent/checklists/wireframe-checklist.md`
- `ba-output-review-agent/checklists/backlog-checklist.md`
- `ba-output-review-agent/checklists/solution-checklist.md`
- `ba-output-review-agent/checklists/traceability-checklist.md`
- `ba-output-review-agent/checklists/process-summary-checklist.md`

## Severity

### CRITICAL

- Sai hoặc bỏ sót bài toán chính.
- Thiếu actor, scope, permission hoặc use case trọng yếu.
- Mâu thuẫn khiến Dev/Test không thể triển khai.
- Traceability đứt giữa Business Function, Permission, Use Case và Screen.
- Critical open question còn mở nhưng tài liệu vẫn claim ready.

### MAJOR

- Thiếu edge case, validation, trạng thái hoặc exception quan trọng.
- Rule nghiệp vụ mơ hồ làm Dev/Test phải tự quyết.
- Artifact không đồng bộ nhưng chưa phá vỡ toàn bộ flow.
- Handoff có rủi ro nếu không sửa.

### MINOR

- Naming, wording, format, readability.
- Gợi ý cải thiện cấu trúc trình bày.
- Thiếu polish nhưng không ảnh hưởng implement/test trực tiếp.

## Token Strategy

Áp dụng 3 tầng đọc context:

```text
Tier 1: Manifest — đọc cây thư mục, tên file, heading chính
Tier 2: Source/Input Discovery — tìm source gốc và đánh Source Coverage
Tier 3: Context Pack — đọc artifact lõi để dựng context
Tier 4: Evidence Read — đọc full section/file khi cần evidence cho finding
```

Không đọc toàn bộ version history nếu user chỉ yêu cầu review bản latest.

## Ngôn Ngữ

Toàn bộ report viết bằng tiếng Việt có dấu đầy đủ.

Thuật ngữ tiếng Anh phổ biến được phép giữ nguyên: URD, SRS, Backlog, Epic, User Story, Wireframe, Use Case, Traceability, Handoff, API, ERD, RBAC.

## Khi User Yêu Cầu

Nếu user nói:

```text
review project cvm
```

Mặc định dùng:

```text
FULL_PROJECT_REVIEW
```

Nếu user nói:

```text
check nhanh
quick audit
```

Dùng:

```text
QUICK_AUDIT
```

Nếu user nói:

```text
review v2 so với v3
review sau khi sửa
delta review
```

Dùng:

```text
DELTA_REVIEW
```

Nếu user nói:

```text
sẵn sàng handoff chưa
final gate
```

Dùng:

```text
FINAL_HANDOFF_GATE
```
