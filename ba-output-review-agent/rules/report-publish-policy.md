# Report Publish Policy

Rule này hướng dẫn `ba-output-review-agent` tự động publish review report sang inbox của BA Agent sau khi review xong.

## Mục tiêu

- Review Agent vẫn độc lập, không sửa artifact output.
- Sau khi tạo report, Review Agent tự gửi feedback có cấu trúc về BA Agent.
- BA Agent nhận report trong `.claude/input/review-reports/` để xử lý ở vòng sau.

## Default target inbox

Khi target là BA Agent System, inbox mặc định:

```text
{target.repo_path}/.claude/input/review-reports/
```

Ví dụ:

```text
/Users/buidung/Documents/workspace/aeh/eduecosystem/ba-agent/.claude/input/review-reports/
```

## Publish source

Report gốc vẫn lưu trong repo review:

```text
ba-output-review-agent/reports/[project]/output-review-report-v[N].md
```

Sau đó copy sang BA Agent inbox với tên:

```text
output-review-[project]-v[N].md
```

Ví dụ:

```text
.claude/input/review-reports/output-review-cvm-v1.md
```

## Auto publish behavior

Nếu `auto_publish_to_ba_agent = true`:

1. Tạo report nội bộ trong repo review.
2. Kiểm tra target inbox tồn tại.
3. Nếu inbox chưa tồn tại, tạo thư mục.
4. Copy report sang inbox.
5. Không overwrite report cũ.
6. Nếu trùng tên, tăng version hoặc suffix:

```text
output-review-cvm-v1.md
output-review-cvm-v2.md
output-review-cvm-v3.md
```

7. Tạo publish summary trong repo review.

## Publish summary

Lưu tại:

```text
ba-output-review-agent/reports/[project]/publish-summary-v[N].md
```

Summary phải ghi:

- Report nguồn.
- Report đã publish sang BA Agent.
- Target inbox.
- Thời điểm publish.
- Có overwrite không: luôn `NO`.
- Next action cho BA Agent.

## Safety rules

- Không sửa `.claude/output/[project]/`.
- Không xóa hoặc ghi đè report cũ trong inbox.
- Không tự gọi BA Agent fix.
- Không tự apply finding.
- Nếu target inbox không ghi được, báo lỗi publish và vẫn giữ report nội bộ.
- Nếu report thiếu `Project Output Fix Handoff`, vẫn publish report để BA đọc, nhưng ghi warning trong publish summary.

## BA Agent expected behavior

Sau khi report được publish, BA Agent nên xử lý như input feedback:

```text
.claude/input/review-reports/output-review-[project]-v[N].md
```

Nếu report có `Project Output Fix Handoff`, BA Agent hoặc output-fix agent sẽ:

- Đọc finding.
- Tạo patch plan.
- Hỏi BA/PO nếu `Requires BA/PO Confirm = YES`.
- Tạo version mới của artifact output.
- Không ghi đè version cũ nếu user không yêu cầu.

## Publish failure

Nếu publish fail:

- Không retry vô hạn.
- Ghi rõ reason.
- Đề xuất user copy report thủ công.

Format:

```text
Publish status: FAILED
Reason: [permission/path/not found]
Manual copy:
from: [internal report path]
to: [target inbox path]
```
