---
name: traceability_audit
description: Audit traceability giữa input, solution, backlog, wireframe, URD/SRS, function, permission, use case và screen.
tools: []
---

# Skill: Traceability Audit

## Mục tiêu

Phát hiện link bị thiếu, mâu thuẫn hoặc orphan giữa các artifact BA.

## Chains

### Project-level chain

Nếu có backlog:

```text
Input -> Epic -> Story -> Wireframe -> URD/SRS
```

Nếu không có backlog:

```text
Input/Research -> Solution -> Wireframe/Prototype -> URD/SRS
```

### URD/SRS internal chain

```text
Business Function -> Permission -> Use Case -> Screen
```

## Entity extraction

### Requirement

Extract từ:

- Input.
- Domain brief gap.
- Clarification.
- Solution.
- Backlog.

Tín hiệu:

- Requirement ID nếu có.
- Bullet scope.
- Capability.
- Business rule.
- User need.

### Business Function

Extract từ:

- Function Tree.
- Section II.2.
- Heading hoặc node lá.

Chỉ xem chức năng lá là item cần trace.

### Permission

Extract từ:

- Permission Matrix.
- RBAC Matrix.
- Role/action/scope.

Chuẩn hóa thành:

```text
Role -> Function/Action -> Allowed/Denied/Condition
```

### Use Case

Extract:

- UC ID.
- UC name.
- Actor.
- Related function.
- Related screen nếu có.

### Screen

Extract:

- Screen ID/name.
- Actor/role.
- Action/button.
- Related UC/function nếu có.

## Audit matrix

Tạo matrix nội bộ:

```md
| Function | Permission | Use Case | Screen | Status | Issue |
|---|---|---|---|---|---|
| Quản lý campaign | Missing | UC-03 | Màn hình campaign | CONFLICT | UC có nhưng permission thiếu |
```

Status:

- `MAPPED`: đủ link.
- `PARTIAL`: link có nhưng thiếu field/role/screen.
- `MISSING`: thiếu link.
- `CONFLICT`: artifact mô tả khác nhau.
- `ORPHAN`: entity xuất hiện một mình không trace tới source/downstream.

## Severity guide

### CRITICAL

- Function chính thiếu Permission hoặc UC.
- UC chính thiếu Screen.
- Actor có quyền hành động nhưng không có Permission.
- Requirement chính từ input không xuất hiện ở URD/SRS.

### MAJOR

- Screen action thiếu UC.
- Rule có ở solution nhưng thiếu ở AC/UC/screen.
- Permission condition không rõ.

### MINOR

- Naming mismatch nhẹ nhưng hiểu được.
- Trace link không ghi ID nhưng có thể suy ra.

## Output in report

Khi có issue traceability, finding phải có:

- Entity bị đứt link.
- Chain bị đứt ở đoạn nào.
- Artifact/section liên quan.
- Impact tới Dev/Test.
- Suggested fix scope.

Ví dụ:

```text
Business Function "Duyệt campaign" có trong Function Tree và UC-05, nhưng Permission Matrix không có quyền tương ứng cho role "Quản lý". Chain bị đứt ở Function -> Permission. Dev không biết role nào được hiển thị action Duyệt; Tester không có căn cứ viết test phân quyền.
```
