# Artifact Discovery Rule

Rule này hướng dẫn `ba-output-review-agent` phát hiện, phân loại và chọn artifact cần đọc khi review output do BA Agent System tạo ra.

## Mục tiêu

- Biết project output có những file nào.
- Chọn đúng latest version theo từng loại artifact.
- Phân biệt artifact core, supporting, optional và version history.
- Không đọc full toàn bộ file ngay từ đầu.

## Project output root

Mặc định target output nằm tại:

```text
.claude/output/[project]/
```

Nếu user cung cấp path khác, dùng path user đưa.

## Source/input discovery

Trước khi chỉ review trong output root, phải chạy:

```text
ba-output-review-agent/rules/source-input-discovery.md
```

Artifact discovery chỉ cho biết BA Agent đã sinh gì; source/input discovery cho biết BA Agent có bám đúng đề bài gốc hay không.

## Artifact groups

### 1. Input And Research

Pattern thường gặp:

```text
research/domain-brief.md
research/domain-gap-analysis.md
clarification/*.md
brainstorm/*.md
```

Vai trò:

- Dựng context nghiệp vụ.
- Kiểm tra output cuối có phản ánh đúng input không.
- Xác định thuật ngữ và domain assumption.

Priority:

```text
CORE_CONTEXT nếu tồn tại
```

### 2. Clarification And Solution

Pattern thường gặp:

```text
solution/solution-v[N].md
solution/*.md
clarification/*.md
```

Vai trò:

- Source chính để hiểu scope, actor, flow, rule, edge case.
- Đối chiếu với URD/SRS và wireframe.

Priority:

```text
CORE_CONTEXT
```

### 3. Backlog

Pattern thường gặp:

```text
backlog/backlog-v[N].md
backlog/*.md
```

Vai trò:

- Đối chiếu Epic/User Story/AC nếu project có backlog.
- Không bắt buộc nếu BA không yêu cầu backlog.

Priority:

```text
SUPPORTING_CONTEXT
```

### 4. Wireframe And Prototype

Pattern thường gặp:

```text
wireframe/wireframe-v[N].md
wireframe/*.md
prototype/lovable-prompt-v[N].md
prototype/*.md
```

Vai trò:

- Đối chiếu screen, state, action, validation, message.
- Kiểm tra UI flow có khớp Use Case không.

Priority:

```text
SUPPORTING_CONTEXT
```

### 5. URD/SRS

Pattern thường gặp:

```text
urd/urd-srs-v[N].md
urd/*.md
```

Vai trò:

- Output chính của BA Agent System.
- Bắt buộc đọc latest khi review toàn project.

Priority:

```text
CORE_CONTEXT
```

### 6. Review, Postcheck, Process Summary

Pattern thường gặp:

```text
urd/qa-report-v[N].md
urd/postcheck-report.md
process-summary.md
traceability-map.md
```

Vai trò:

- Biết issue nào đã được review nội bộ.
- Kiểm tra decision, assumption, open question, traceability.

Priority:

```text
CORE_CONTEXT cho traceability-map.md và process-summary.md
SUPPORTING_CONTEXT cho qa/postcheck report
```

## Latest version detection

Với file có pattern `v[N]`:

1. Extract số nguyên `N`.
2. Chọn file có `N` lớn nhất.
3. Nếu trùng `N`, chọn file có modified time mới hơn nếu tool hỗ trợ.
4. Nếu không extract được version, đánh dấu `unversioned`.

Ví dụ:

```text
urd-srs-v1.md
urd-srs-v2.md
urd-srs-v10.md
```

Latest là:

```text
urd-srs-v10.md
```

Không sort theo string vì `v10` sẽ đứng trước `v2` nếu sort sai.

## Artifact inventory output

Khi bắt đầu review, agent phải tạo inventory nội bộ theo format:

```md
## Artifact Inventory

| Group | File | Version | Role | Read Level | Reason |
|---|---|---:|---|---|---|
| URD/SRS | urd/urd-srs-v2.md | 2 | CORE_CONTEXT | FULL | Output chính |
| Traceability | traceability-map.md | - | CORE_CONTEXT | FULL | Kiểm tra chain |
| Wireframe | wireframe/wireframe-v3.md | 3 | SUPPORTING_CONTEXT | SECTION | Đối chiếu screen |
```

`Read Level` gồm:

- `MANIFEST`: chỉ đọc tên file/heading.
- `SECTION`: đọc section liên quan.
- `FULL`: đọc toàn bộ file.
- `ON_DEMAND`: chỉ đọc khi có dấu hiệu finding.

Trong `FULL_PROJECT_REVIEW`, không dùng `ON_DEMAND` cho latest supporting artifacts. Ít nhất phải đọc `MANIFEST` hoặc `SECTION` của mọi latest supporting artifact trước khi đưa finding.

## Required artifact expectations

## FULL_PROJECT_REVIEW read requirements

Với `FULL_PROJECT_REVIEW`, bắt buộc:

- Read `FULL` latest URD/SRS hoặc output chính.
- Read `FULL` traceability map nếu có.
- Read `FULL` process summary nếu có.
- Read `FULL` latest solution/clarification nếu có.
- Read ít nhất `SECTION` latest wireframe/prototype/backlog nếu có.
- Read `FULL` supporting artifact khi finding chạm tới artifact đó hoặc khi artifact đó trace trực tiếp tới URD/SRS.

Mục tiêu: tránh hình thành finding trước khi agent biết supporting artifact có gì.

### Luôn kỳ vọng

- Ít nhất một output chính: URD/SRS hoặc tài liệu equivalent user yêu cầu.
- Nếu có URD/SRS final: nên có process summary và traceability map.

### Optional

- Backlog, Epic, User Story, AC.
- Wireframe.
- React prototype.
- Domain brief.

Không flag optional artifact là lỗi nếu workflow hoặc user không yêu cầu.

## Missing artifact severity

### CRITICAL

- Không có artifact chính để review.
- URD/SRS claim ready nhưng thiếu file URD/SRS latest.
- Traceability map bắt buộc cho SYNC nhưng không tồn tại.

### MAJOR

- Thiếu process summary trước handoff.
- Thiếu traceability map trước final handoff.
- Có wireframe/prototype nhưng URD/SRS không trace tới screen.

### MINOR

- Version naming không nhất quán nhưng vẫn nhận diện được latest.
- File nằm lệch thư mục convention nhưng không ảnh hưởng review.

## Ignore patterns

Không review như artifact nghiệp vụ trừ khi user yêu cầu:

```text
.DS_Store
*.png
*.jpg
*.jpeg
*.gif
*.webp
node_modules/
dist/
build/
```

Image/wireframe screenshot chỉ dùng làm supporting evidence nếu có tool đọc ảnh và user yêu cầu review UI trực quan.
