---
name: context_reconstruction
description: Dựng Project Context Pack trước khi review sâu output BA.
tools: []
---

# Skill: Context Reconstruction

## Mục tiêu

Tạo `Project Context Pack` để reviewer nắm context dự án trước khi đưa finding.

## Input

- Artifact inventory.
- Source/Input Discovery result.
- Core context artifacts.
- Latest URD/SRS.
- Traceability map và process summary nếu có.

## Output

Dùng template:

```text
ba-output-review-agent/templates/project-context-pack-template.md
```

## Quy trình

### Step 1 — Extract project purpose

Tìm từ primary source trước, sau đó đối chiếu derived source và output:

- Bài toán nghiệp vụ.
- Mục tiêu.
- Pain point.
- Kết quả kỳ vọng.

Nếu các artifact mô tả khác nhau, ghi conflict.

Nếu không có primary source, ghi rõ source limitation và không nâng context confidence quá `MEDIUM`.

### Step 2 — Extract actors and stakeholders

Tổng hợp actor từ:

- Solution.
- Workflow.
- Permission Matrix.
- RBAC Matrix.
- Use Case.
- Screen spec.

Flag nếu:

- Actor xuất hiện ở UC nhưng không có trong Permission.
- Role xuất hiện ở Permission nhưng không có trong flow.
- Cùng role có nhiều tên.

### Step 3 — Extract scope

Tách:

- In scope.
- Out of scope.
- Scope ambiguity.
- Scope creep signal.

Scope creep signal là feature/rule xuất hiện ở output cuối nhưng không có source ở input/solution/decision log.

### Step 4 — Extract core flows

Mỗi flow cần:

- Actor.
- Trigger.
- Main steps.
- Success outcome.
- Alternative/exception quan trọng.
- Source artifact.

### Step 5 — Extract business rules

Tổng hợp:

- Validation.
- Permission.
- State transition.
- Approval rule.
- Calculation.
- Limit/quota.
- Message/wording nếu quan trọng.

### Step 6 — Extract assumptions and OQs

Tổng hợp:

- Assumption explicit.
- Assumption implicit.
- Open Question còn mở.
- OQ critical ảnh hưởng handoff.

### Step 7 — Context confidence

Đánh confidence:

| Confidence | Điều kiện |
|---|---|
| HIGH | Có đủ input/solution/latest URD/traceability; artifact khớp nhau |
| MEDIUM | Có latest URD/SRS và một số context nhưng thiếu source gốc |
| LOW | Không đủ artifact để hiểu bài toán hoặc artifact mâu thuẫn lớn |

Nếu `LOW`, không review sâu kiểu khẳng định. Tạo finding về thiếu context hoặc hỏi user bổ sung artifact.

## Nguyên tắc

- Context Pack không phải nơi bịa nghiệp vụ.
- Nếu thông tin chỉ suy ra, đánh confidence `MEDIUM` hoặc `LOW`.
- Nếu thông tin không có, ghi `Không tìm thấy trong artifact đã đọc`.
- Không quote dài.
