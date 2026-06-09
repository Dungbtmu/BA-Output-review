# Publish Summary — {{project}} — v{{version}}

| Trường | Nội dung |
|---|---|
| Project | {{project}} |
| Publish status | {{SUCCESS | FAILED}} |
| Publish time | {{publish_time}} |
| Source report | {{source_report_path}} |
| Target inbox | {{target_inbox_path}} |
| Published report | {{published_report_path}} |
| Overwrite | NO |

## Result

{{result_summary}}

## Handoff Content

| Section | Present | Note |
|---|---|---|
| Review Findings | YES / NO | {{note}} |
| Agent System Fix Handoff | YES / NO | {{note}} |
| Project Output Fix Handoff | YES / NO | {{note}} |

## Next Action For BA Agent

- Đọc report tại `{{published_report_path}}`.
- Nếu có `Project Output Fix Handoff`, tạo patch plan cho đúng Target Artifact/Target Section.
- Nếu có finding `Requires BA/PO Confirm = YES`, hỏi BA/PO trước khi sửa.
- Khi sửa output, tạo version mới và không overwrite version cũ nếu user không yêu cầu.

## Failure Handling

Nếu publish failed:

```text
Manual copy:
from: {{source_report_path}}
to: {{target_inbox_path}}
```
