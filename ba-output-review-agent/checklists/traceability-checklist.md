# Traceability Output Checklist

Checklist review traceability giữa các artifact BA.

## Required chains

Nếu có backlog:

```text
Input -> Epic -> Story -> Wireframe -> URD/SRS
```

Nếu không có backlog:

```text
Input/Research -> Solution -> Wireframe/Prototype -> URD/SRS
```

Traceability nội bộ URD/SRS:

```text
Business Function -> Permission -> Use Case -> Screen
```

## Checks

- Requirement trong input có output tương ứng.
- Function Tree không có orphan function.
- Permission Matrix không có orphan permission.
- Use Case không có orphan actor/function.
- Screen không có orphan action.
- Open Question critical không biến mất không dấu vết.
- Assumption dùng trong output có source hoặc được ghi rõ.

## Status

| Status | Nghĩa |
|---|---|
| `MAPPED` | Link rõ ràng |
| `PARTIAL` | Có link nhưng thiếu thông tin |
| `MISSING` | Không tìm thấy link |
| `CONFLICT` | Hai artifact mô tả khác nhau |

## Common findings

- Input có requirement nhưng URD/SRS thiếu.
- Screen có button không trace tới UC.
- UC có actor không tồn tại trong Permission Matrix.
- Permission có role/action không xuất hiện ở function hoặc screen.
