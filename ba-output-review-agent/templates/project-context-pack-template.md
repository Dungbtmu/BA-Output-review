# Project Context Pack — {{project}}

> Artifact trung gian để `ba-output-review-agent` dựng lại context trước khi review sâu. Không phải output chính cho PO/Dev, chỉ dùng làm working context của reviewer.

## 1. Source Map

| Artifact | Path | Read Level | Context Extracted |
|---|---|---|---|
| {{artifact_name}} | {{path}} | MANIFEST / SECTION / FULL | {{summary}} |

### Source/Input Coverage

| Source | Path | Strength | Read Level | Limitation |
|---|---|---|---|---|
| {{source_name}} | {{source_path}} | PRIMARY / DERIVED / REFERENCE / UNKNOWN | Manifest / Section / Full / Not readable | {{limitation}} |

## 2. Business Understanding

| Khía cạnh | Nội dung |
|---|---|
| Bài toán nghiệp vụ | {{business_problem}} |
| Mục tiêu | {{goals}} |
| Người dùng/Actor chính | {{actors}} |
| Stakeholder liên quan | {{stakeholders}} |
| Trigger chính | {{main_triggers}} |
| Kết quả kỳ vọng | {{expected_outcomes}} |

## 3. Scope Understanding

### In Scope

- {{in_scope_item}}

### Out Of Scope

- {{out_of_scope_item}}

### Scope Ambiguity

- {{scope_ambiguity}}

## 4. Core Flow Map

| Flow ID | Flow | Actor | Trigger | Success Outcome | Source Artifact |
|---|---|---|---|---|---|
| FLOW-001 | {{flow_name}} | {{actor}} | {{trigger}} | {{outcome}} | {{source}} |

## 5. Business Rule Map

| Rule ID | Rule | Applies To | Source | Confidence |
|---|---|---|---|---|
| RULE-001 | {{rule}} | {{function_or_flow}} | {{source}} | HIGH / MEDIUM / LOW |

## 6. Actor And Permission Map

| Actor/Role | Responsibilities | Permissions Mentioned | Source Artifact | Ambiguity |
|---|---|---|---|---|
| {{actor}} | {{responsibility}} | {{permissions}} | {{source}} | {{ambiguity}} |

## 7. Function, Use Case And Screen Map

| Business Function | Use Case | Screen/UI | Status |
|---|---|---|---|
| {{function}} | {{uc_id}} | {{screen}} | MAPPED / PARTIAL / MISSING |

## 8. Assumptions And Open Questions

### Assumptions

| ID | Assumption | Source | Risk If Wrong |
|---|---|---|---|
| A-001 | {{assumption}} | {{source}} | {{risk}} |

### Open Questions

| ID | Question | Severity | Blocks Handoff? |
|---|---|---|---|
| OQ-001 | {{question}} | CRITICAL / MAJOR / MINOR | YES / NO |

## 9. Context Confidence

**Confidence:** {{HIGH | MEDIUM | LOW}}

**Source Coverage:** {{HIGH | MEDIUM | LOW}}

**Lý do:**

- {{reason}}

**Nếu confidence LOW, không review sâu toàn bộ. Thay vào đó tạo finding về thiếu context hoặc hỏi user bổ sung artifact.**
