# Source/Input Discovery Rule

Rule này bắt buộc `ba-output-review-agent` tìm và đánh giá source/input gốc trước khi kết luận BA Agent có hiểu đúng context dự án hay không.

## Mục tiêu

- Không chỉ đối chiếu các artifact do BA Agent tự sinh với nhau.
- Tìm source gốc từ PO/stakeholder, PRD, BRD, note, PDF, raw prompt hoặc file input liên quan.
- Đánh giá source coverage trước khi đưa finding về business correctness.

## Source roots

Khi target là BA Agent System, scan các vị trí sau nếu tồn tại:

```text
.claude/input/
.claude/input/Draft/
.claude/input/review-reports/
.claude/output/[project]/brainstorm/
.claude/output/[project]/research/
.claude/output/[project]/clarification/
.claude/output/[project]/solution/
```

Nếu có config, dùng thêm:

```text
target.input_root
artifact_patterns.input
artifact_patterns.source
```

## Source candidates

Ưu tiên nhận diện:

- PRD/BRD/URD/SRS gốc do PO/stakeholder cung cấp.
- Meeting note, raw note, transcript, email summary.
- PDF nghiệp vụ đã extract thành Markdown/text.
- Brainstorm Board.
- Domain Brief.
- Clarification output.
- Solution output.
- Process summary có Decision Log, Assumption Register, Handoff Note.
- Link/path được artifact output nhắc tới.

## Discovery process

### Step 1 — Scan source roots

Liệt kê file trong source roots và chọn candidate có liên quan tới project.

Tín hiệu liên quan:

- Tên project hoặc slug project.
- Tên domain/module chính.
- Actor/feature name xuất hiện trong output.
- File được process summary/URD/SRS/solution nhắc tới.

### Step 2 — Classify source strength

| Strength | Điều kiện |
|---|---|
| `PRIMARY` | PRD/BRD/raw note/PO input trực tiếp |
| `DERIVED` | Brainstorm, clarification, solution, domain brief do BA Agent sinh |
| `REFERENCE` | Template, guideline, sample, domain reference |
| `UNKNOWN` | Có thể liên quan nhưng chưa đủ chắc |

### Step 3 — Read policy

Với `FULL_PROJECT_REVIEW`:

- Đọc full hoặc section chính của mọi `PRIMARY` source liên quan.
- Đọc full latest `DERIVED` source quan trọng: clarification, solution, domain brief nếu có.
- Với source dài/PDF extract kém, đọc heading/summary và ghi limitation.

Với `QUICK_AUDIT`:

- Ít nhất phải kiểm tra có source gốc hay không.
- Nếu không đọc source, không kết luận chắc về business correctness.

Với `DELTA_REVIEW`:

- Đọc source liên quan tới phần thay đổi.

## Source coverage

Mỗi review phải ghi `Source Coverage`:

| Coverage | Điều kiện |
|---|---|
| `HIGH` | Có primary source và derived source, artifact khớp nhau |
| `MEDIUM` | Có derived source nhưng thiếu primary source |
| `LOW` | Chỉ có output cuối hoặc source mâu thuẫn/không đọc được |

## Confidence rule

- Nếu `Source Coverage = HIGH`: Context Confidence có thể là `HIGH`.
- Nếu `Source Coverage = MEDIUM`: Context Confidence tối đa là `MEDIUM`.
- Nếu `Source Coverage = LOW`: Context Confidence tối đa là `LOW`; không được đưa finding khẳng định về business correctness, chỉ ghi limitation/open question.

## Finding limitation

Finding về business correctness bắt buộc có source coverage:

```md
- **Confidence:** HIGH / MEDIUM
- **Source Coverage:** HIGH / MEDIUM
```

Không tạo finding `CRITICAL` về business correctness nếu source coverage dưới `MEDIUM`.

## Missing source severity

### CRITICAL

- Agent được yêu cầu review "BA Agent hiểu đúng input không" nhưng không có bất kỳ primary/derived source nào ngoài output cuối.

### MAJOR

- Có derived source nhưng thiếu primary source, trong khi report vẫn cần đánh giá business correctness.

### MINOR

- Source tồn tại nhưng naming/path chưa rõ, cần BA chuẩn hóa để lần sau discover dễ hơn.
