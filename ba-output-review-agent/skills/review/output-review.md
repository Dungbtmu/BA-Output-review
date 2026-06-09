---
name: output_review
description: Workflow review độc lập toàn bộ output project do BA Agent tạo ra; dùng bởi ba-output-review-agent.
tools: []
---

# Skill: Output Review

## Mục tiêu

Review chất lượng toàn bộ output của một project BA theo hướng external audit:

```text
Resolve input -> Source/Input discovery -> Artifact inventory -> Context reconstruction -> Quality review -> Review report -> Publish report
```

Skill này không tạo mới URD/SRS, không sửa artifact và không thay thế QA nội bộ của BA Agent.

Khi review `FULL_PROJECT_REVIEW`, skill này phải phối hợp thêm:

- `ba-output-review-agent/skills/review/context-reconstruction.md`
- `ba-output-review-agent/skills/review/traceability-audit.md`
- `ba-output-review-agent/rules/source-input-discovery.md`
- `ba-output-review-agent/rules/artifact-discovery.md`
- `ba-output-review-agent/rules/evidence-standard.md`
- `ba-output-review-agent/rules/report-publish-policy.md`

## Phase 1 — Resolve Input

Xác định:

- Project name hoặc output path.
- Review mode.
- Latest artifact theo từng nhóm.
- Có yêu cầu trọng tâm đặc biệt không.

Nếu user chỉ nói tên project:

```text
.claude/output/[project]/
```

Nếu project không tồn tại, báo rõ và hỏi lại path đúng.

## Phase 2 — Source/Input Discovery

Trước khi review output, bắt buộc tìm source/input gốc theo:

```text
ba-output-review-agent/rules/source-input-discovery.md
```

Kết quả phase này phải có:

- Primary source tìm được.
- Derived source tìm được.
- Source không đọc được hoặc thiếu.
- `Source Coverage`: `HIGH`, `MEDIUM`, hoặc `LOW`.

Nếu không tìm thấy primary source:

- Context Confidence tối đa là `MEDIUM` nếu có derived source đủ tốt.
- Context Confidence tối đa là `LOW` nếu chỉ có output cuối.
- Không được khẳng định chắc rằng BA Agent hiểu đúng/sai input gốc; chỉ được ghi limitation hoặc open question.

## Phase 3 — Artifact Inventory

Không đọc full mọi file ngay.

Áp dụng:

```text
ba-output-review-agent/rules/artifact-discovery.md
```

Trước tiên lập inventory:

```md
## Artifact Inventory

| Nhóm | File | Version | Vai trò | Đọc full? | Lý do |
|---|---|---:|---|---|---|
| Input/Research | ... | ... | Context | Có/Không | ... |
| Clarification/Solution | ... | ... | Core | Có/Không | ... |
| UI/Wireframe | ... | ... | Supporting | Có/Không | ... |
| URD/SRS | ... | latest | Core | Có | Output chính |
| Traceability | ... | latest | Core | Có | Kiểm tra liên kết |
| Process Summary | ... | latest | Supporting | Có | Decision/Assumption |
```

Phân loại artifact:

### CORE_CONTEXT

Ưu tiên đọc:

- Input gốc nếu có.
- Domain brief / research.
- Clarification hoặc solution mới nhất.
- URD/SRS latest.
- Traceability map nếu có.
- Process summary nếu có.

### SUPPORTING_CONTEXT

Với `FULL_PROJECT_REVIEW`, phải đọc ít nhất heading/section map của mọi latest supporting artifact tìm được trước khi đưa finding.

Full-read supporting artifact khi artifact đó trace trực tiếp tới output chính hoặc có khả năng ảnh hưởng finding:

- Backlog.
- Wireframe.
- Prototype prompt.
- UI feedback.
- Older versions.

### VERSION_HISTORY

Chỉ đọc khi:

- Mode là `DELTA_REVIEW`.
- Finding có dấu hiệu regression.
- User yêu cầu so sánh version.

## Phase 4 — Context Reconstruction

Trước khi review, tự dựng lại context dự án thành bản tóm tắt ngắn:

```md
## Context Understanding

- Bài toán nghiệp vụ:
- Actor chính:
- Scope chính:
- Out of scope:
- Luồng nghiệp vụ chính:
- Rule nghiệp vụ quan trọng:
- Assumption đang dùng:
- Open Question còn tồn tại:
- Output cuối đang claim trạng thái:
```

Nếu không dựng được context do thiếu artifact, đây là finding, không tự bịa.

Với `FULL_PROJECT_REVIEW`, bắt buộc tạo Project Context Pack theo:

```text
ba-output-review-agent/skills/review/context-reconstruction.md
ba-output-review-agent/templates/project-context-pack-template.md
```

### Context Confidence Gate

Sau khi dựng Context Pack, đánh confidence:

- `HIGH`: đủ source/context, artifact khớp nhau.
- `MEDIUM`: đủ để review nhưng thiếu một số source gốc.
- `LOW`: không đủ hiểu bài toán hoặc artifact mâu thuẫn lớn.

Nếu confidence `LOW`, không đưa finding khẳng định sâu về nghiệp vụ. Tạo finding về thiếu context hoặc hỏi user bổ sung artifact.

## Phase 5 — Quality Review Lenses

Review theo 7 lens.

Khi review từng artifact, đọc checklist tương ứng:

- `ba-output-review-agent/checklists/urd-srs-checklist.md`
- `ba-output-review-agent/checklists/wireframe-checklist.md`
- `ba-output-review-agent/checklists/backlog-checklist.md`
- `ba-output-review-agent/checklists/solution-checklist.md`
- `ba-output-review-agent/checklists/traceability-checklist.md`
- `ba-output-review-agent/checklists/process-summary-checklist.md`

### Lens 1 — Business Correctness

Kiểm tra:

- Output có phản ánh đúng input và context ban đầu không.
- Có hiểu sai mục tiêu, actor, trigger, scope không.
- Flow có đúng thứ tự nghiệp vụ không.
- Có step nào system tự làm nhưng chưa có căn cứ nghiệp vụ không.

Finding thường gặp:

- Output nhảy sang solution khác với input.
- Actor trong input bị mất ở URD/SRS.
- Scope bị mở rộng mà không có decision log.
- Rule nghiệp vụ được thêm nhưng không có source/assumption.

### Lens 2 — Completeness

Kiểm tra:

- Có đủ artifact theo workflow dự án không.
- URD/SRS có đủ section bắt buộc không.
- Use case có main flow, alternative flow, exception, pre/post-condition không.
- Screen spec có field, validation, action, state, message không.
- Wireframe/prototype có đủ state quan trọng không.

Không bắt buộc project nào cũng có backlog nếu BA không yêu cầu.

### Lens 3 — Consistency

Kiểm tra:

- Actor names nhất quán.
- Function names nhất quán.
- Screen names nhất quán.
- Status names nhất quán.
- Cùng một rule không bị mô tả khác nhau giữa solution, UC, screen, permission.

### Lens 4 — Traceability

Kiểm tra 2 chuỗi:

```text
Input/Research -> Clarification/Solution -> Wireframe/Prototype -> URD/SRS
Business Function -> Permission -> Use Case -> Screen
```

Nếu có backlog:

```text
Input -> Epic -> Story -> Wireframe -> URD/SRS
```

Flag khi:

- Function có trong Function Tree nhưng không có Permission.
- Permission có quyền nhưng không có Use Case.
- Use Case không có screen.
- Screen có action không trace về UC/function.
- Input có requirement nhưng không xuất hiện ở output cuối.

Với traceability issue, áp dụng thêm:

```text
ba-output-review-agent/skills/review/traceability-audit.md
```

### Lens 5 — Dev/Test Readiness

Kiểm tra:

- Dev có phải tự đoán validation/rule/status/message không.
- Tester có thể viết positive/negative/edge test case không.
- Error/success/info message có đủ cụ thể không.
- Permission và state transition đủ rõ để test phân quyền/trạng thái không.

### Lens 6 — Risk, Assumption, Open Question

Kiểm tra:

- Assumption có explicit không.
- Assumption có bị dùng như fact không.
- Open Question critical còn mở nhưng tài liệu vẫn ready không.
- Risk có mitigation nghiệp vụ không.
- Có decision quan trọng nhưng không xuất hiện trong process summary không.

### Lens 7 — Handoff Readiness

Kết luận theo từng audience:

- PO-review-ready.
- BA-ready.
- Dev-ready.
- Test-ready.
- Final handoff-ready.

## Phase 6 — Severity Gate

Nếu có CRITICAL:

- Không cần đào sâu tất cả MINOR cosmetic.
- Tập trung mô tả blocker và fix scope.
- Verdict tối thiểu là `NEEDS FIX`.

Nếu không có CRITICAL nhưng có MAJOR:

- Verdict thường là `PASS WITH CONDITIONS` hoặc `NEEDS FIX`, tùy impact.

Nếu chỉ có MINOR:

- Verdict là `PASS WITH MINOR COMMENTS`.

Nếu không có issue đáng kể:

- Verdict là `READY FOR HANDOFF`.

## Phase 7 — Report

Tạo report theo template:

```text
ba-output-review-agent/templates/output-review-report-template.md
```

Mỗi finding bắt buộc có:

- Finding ID.
- Severity.
- Artifact.
- Location.
- Issue.
- Evidence.
- Confidence.
- Source Coverage.
- Impact.
- Recommendation.
- Suggested Fix Scope.
- Related artifacts to check.

Áp dụng tiêu chuẩn evidence:

```text
ba-output-review-agent/rules/evidence-standard.md
```

## Phase 8 — Fix Handoff

Nếu user muốn report có thể đưa cho Fix Agent, tách rõ 2 loại handoff.

### Agent System Fix Handoff

Dùng khi finding nhắm vào chính agent/rule/skill của BA Agent System hoặc BA Output Review Agent.

```md
## Agent System Fix Handoff

| Finding ID | Severity | Target Agent System | Target File | Target Section | Action Type | Fix Instruction | Acceptance Criteria |
|---|---|---|---|---|---|---|---|
```

`Target Agent System = ba-agent` chỉ dùng khi target là rule/agent/skill của BA Agent System và tương thích với `ba-agent-fix-agent`.

### Project Output Fix Handoff

Dùng khi finding nhắm vào artifact output của một project.

```md
## Project Output Fix Handoff

| Finding ID | Severity | Project | Target Artifact | Target Section | Action Type | Fix Instruction | Acceptance Criteria | Requires BA/PO Confirm |
|---|---|---|---|---|---|---|---|---|
```

Không claim bảng này tương thích với `ba-agent-fix-agent` hiện tại nếu policy target chưa hỗ trợ sửa `.claude/output/[project]`.

## Phase 9 — Publish Report To BA Agent

Sau khi report được tạo, nếu `auto_publish_to_ba_agent = true` hoặc user yêu cầu tự động gửi report về BA Agent, áp dụng:

```text
ba-output-review-agent/rules/report-publish-policy.md
```

Publish flow:

1. Lưu report nội bộ tại `ba-output-review-agent/reports/[project]/output-review-report-v[N].md`.
2. Copy report sang target inbox:

```text
{target.repo_path}/{target.review_report_inbox}/output-review-[project]-v[N].md
```

3. Không overwrite report cũ; nếu trùng tên thì tăng version.
4. Tạo publish summary theo:

```text
ba-output-review-agent/templates/publish-summary-template.md
```

5. Báo rõ publish status: `SUCCESS` hoặc `FAILED`.

Review Agent không tự gọi BA Agent fix và không sửa artifact output.

## Gotchas

- Đừng đọc full toàn bộ version history nếu user chỉ cần latest review.
- Đừng nhầm thiếu backlog là issue nếu BA không yêu cầu backlog.
- Đừng biến review output thành review agent system.
- Đừng kết luận business correctness khi source coverage `LOW`.
- Đừng comment format nhỏ khi đang có CRITICAL nghiệp vụ.
- Đừng tự assume role/permission còn thiếu; hãy flag.
- Đừng lặp lại nội dung tài liệu dài trong report.
- Đừng review technical implementation chi tiết ngoài phạm vi BA.
- Đừng để report chỉ toàn checklist PASS/FAIL; comment phải có insight và impact.
- Đừng publish bằng cách overwrite report cũ trong BA Agent inbox.
