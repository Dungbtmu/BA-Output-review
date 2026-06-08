# Token And Context Policy

Rule này giúp `ba-output-review-agent` review có context nhưng không đốt token bằng cách đọc toàn bộ repo ngay từ đầu.

## Nguyên tắc

1. Inventory trước, full-read sau.
2. Đọc latest artifact trước, version cũ chỉ đọc khi cần so sánh.
3. Source/Input discovery trước khi kết luận business correctness.
4. Dựng context pack ngắn trước khi review chi tiết.
5. Mỗi finding phải có evidence đủ dùng, không quote dài.
6. Nếu phát hiện CRITICAL sớm, ưu tiên blocker thay vì đào sâu cosmetic.

## Context tiers

### Tier 1 — Manifest

Đọc nhẹ:

- Cây thư mục project output.
- Tên file.
- Version.
- Heading chính.
- Artifact type.

Mục tiêu: biết project có gì.

### Tier 2 — Context Pack

Đọc có chọn lọc:

- Input/research/solution summary.
- Latest URD/SRS.
- Traceability map.
- Process summary.
- Source coverage từ Source/Input Discovery.

Mục tiêu: dựng lại bài toán, actor, scope, flow, assumption.

### Tier 3 — Evidence Read

Đọc full file hoặc section cụ thể khi:

- Có dấu hiệu mâu thuẫn.
- Cần evidence cho finding.
- Cần đối chiếu traceability.
- User yêu cầu full review một artifact.

## Mode budget

### QUICK_AUDIT

Đọc:

- Manifest.
- Latest URD/SRS headings + sections chính.
- Traceability map nếu có.
- Process summary nếu có.

Không đọc:

- Tất cả version cũ.
- Toàn bộ wireframe/prototype trừ khi có dấu hiệu blocker.

### FULL_PROJECT_REVIEW

Đọc:

- Manifest.
- Source/Input Discovery result.
- Primary source liên quan nếu tìm được.
- Latest derived source quan trọng: domain brief, clarification, solution.
- Core context.
- Latest URD/SRS full hoặc theo section chính.
- Traceability map.
- Process summary.
- Heading + section map của mọi latest supporting artifact.
- Full-read supporting artifact có trace trực tiếp tới URD/SRS hoặc liên quan tới finding.

Không đọc:

- Version cũ không liên quan.
- File input raw quá dài nếu đã có primary/derived summary đủ tin cậy; phải ghi limitation nếu không đọc full.

### DELTA_REVIEW

Đọc:

- File cũ và mới hoặc diff nếu có.
- Section thay đổi.
- Artifact liên quan tới section thay đổi.

Không lặp lại findings cũ nếu không bị ảnh hưởng.

### FINAL_HANDOFF_GATE

Đọc:

- Latest URD/SRS.
- Source coverage summary nếu đã có.
- Latest review report nếu có.
- Traceability map.
- Process summary.

Chỉ output blocker, warning và verdict.

## Evidence policy

Evidence tốt:

- Ghi rõ artifact + section.
- Trích đoạn rất ngắn hoặc paraphrase chính xác.
- Nêu đối chiếu giữa 2 artifact nếu có mismatch.

Evidence không tốt:

- Quote nguyên section dài.
- Nói "tài liệu có vẻ thiếu" nhưng không chỉ location.
- Dựa vào suy đoán không có source.

## Stop conditions

Dừng review và hỏi user khi:

- Không xác định được project/path.
- Project output không tồn tại.
- Không có artifact nào đủ để dựng context.

Không dừng khi:

- Thiếu thông tin minor.
- Thiếu backlog optional.
- Thiếu version history nhưng latest artifact đủ review.

Các trường hợp không dừng phải được ghi thành assumption hoặc finding.
