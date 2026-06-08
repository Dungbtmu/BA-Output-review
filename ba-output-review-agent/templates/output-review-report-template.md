# Independent BA Output Review Report — {{project}}

## 1. Review Scope

| Trường | Nội dung |
|---|---|
| Project | {{project}} |
| Review mode | {{review_mode}} |
| Thời điểm review | {{review_date}} |
| Reviewer | ba-output-review-agent |
| Output path | {{output_path}} |
| Latest output reviewed | {{latest_output}} |
| Source Coverage | {{HIGH | MEDIUM | LOW}} |

### Reviewed Artifacts

| Nhóm | Artifact | Version/Date | Vai trò trong review | Mức đọc |
|---|---|---|---|---|
| {{group}} | {{artifact_path}} | {{version}} | {{role}} | Manifest / Section / Full |

### Source/Input Coverage

| Source | Path | Strength | Read Level | Limitation |
|---|---|---|---|---|
| {{source_name}} | {{source_path}} | PRIMARY / DERIVED / REFERENCE / UNKNOWN | Manifest / Section / Full / Not readable | {{limitation}} |

### Out Of Review Scope

- {{out_of_scope_item}}

## 2. Executive Verdict

**Verdict:** {{READY_FOR_HANDOFF | PASS_WITH_MINOR_COMMENTS | PASS_WITH_CONDITIONS | NEEDS_FIX}}

**Tóm tắt số lượng finding:**

| Severity | Số lượng |
|---|---:|
| CRITICAL | {{critical_count}} |
| MAJOR | {{major_count}} |
| MINOR | {{minor_count}} |

**Nhận định tổng quan:**

{{executive_summary}}

## 3. Context Understanding

| Khía cạnh | Agent hiểu từ artifact |
|---|---|
| Bài toán nghiệp vụ | {{business_problem}} |
| Actor chính | {{actors}} |
| Scope chính | {{scope}} |
| Out of scope | {{out_of_scope}} |
| Luồng nghiệp vụ chính | {{main_flows}} |
| Rule nghiệp vụ quan trọng | {{business_rules}} |
| Assumption đang dùng | {{assumptions}} |
| Open Question còn tồn tại | {{open_questions}} |

### Context Confidence

**Mức độ tự tin:** {{HIGH | MEDIUM | LOW}}

**Lý do:** {{context_confidence_reason}}

## 4. Findings

### CRITICAL — Phải sửa trước khi handoff

#### CRITICAL-001 — {{finding_title}}

- **Artifact:** {{artifact}}
- **Location:** {{section_or_anchor}}
- **Issue:** {{issue}}
- **Evidence:** {{evidence}}
- **Confidence:** {{HIGH | MEDIUM}}
- **Source Coverage:** {{HIGH | MEDIUM}}
- **Impact:** {{impact}}
- **Recommendation:** {{recommendation}}
- **Suggested Fix Scope:** {{fix_scope}}
- **Related artifacts to check:** {{related_artifacts}}

### MAJOR — Ảnh hưởng đáng kể, nên sửa

#### MAJOR-001 — {{finding_title}}

- **Artifact:** {{artifact}}
- **Location:** {{section_or_anchor}}
- **Issue:** {{issue}}
- **Evidence:** {{evidence}}
- **Confidence:** {{HIGH | MEDIUM}}
- **Source Coverage:** {{HIGH | MEDIUM}}
- **Impact:** {{impact}}
- **Recommendation:** {{recommendation}}
- **Suggested Fix Scope:** {{fix_scope}}
- **Related artifacts to check:** {{related_artifacts}}

### MINOR — Cải thiện chất lượng

#### MINOR-001 — {{finding_title}}

- **Artifact:** {{artifact}}
- **Location:** {{section_or_anchor}}
- **Issue:** {{issue}}
- **Evidence:** {{evidence}}
- **Confidence:** {{HIGH | MEDIUM}}
- **Source Coverage:** {{HIGH | MEDIUM | LOW}}
- **Impact:** {{impact}}
- **Recommendation:** {{recommendation}}
- **Suggested Fix Scope:** {{fix_scope}}

## 5. Traceability Assessment

| Chain | Status | Comment |
|---|---|---|
| Input/Research -> Solution -> URD/SRS | {{PASS/FAIL/WARNING}} | {{comment}} |
| Input -> Epic/Story -> Wireframe -> URD/SRS | {{PASS/FAIL/WARNING/NOT_APPLICABLE}} | {{comment}} |
| Business Function -> Permission -> Use Case -> Screen | {{PASS/FAIL/WARNING}} | {{comment}} |
| Open Question -> Assumption -> Final Output | {{PASS/FAIL/WARNING}} | {{comment}} |

## 6. Handoff Readiness

| Audience | Status | Comment |
|---|---|---|
| PO-review-ready | {{YES/NO/WITH_CONDITIONS}} | {{comment}} |
| BA-ready | {{YES/NO/WITH_CONDITIONS}} | {{comment}} |
| Dev-ready | {{YES/NO/WITH_CONDITIONS}} | {{comment}} |
| Test-ready | {{YES/NO/WITH_CONDITIONS}} | {{comment}} |
| Final handoff-ready | {{YES/NO/WITH_CONDITIONS}} | {{comment}} |

## 7. Recommended Next Action

### Fix ngay

- {{critical_or_major_fix}}

### Có thể để version sau

- {{minor_or_improvement}}

### Cần hỏi PO/stakeholder

- {{open_question}}

## 8. Agent System Fix Handoff

> Dùng khi finding nhắm vào agent/rule/skill. Section này có thể tương thích với `ba-agent-fix-agent` nếu `Target Agent System = ba-agent` và target file nằm trong allowlist policy.

| Finding ID | Severity | Target Agent System | Target File | Target Section | Action Type | Fix Instruction | Acceptance Criteria |
|---|---|---|---|---|---|---|---|
| {{finding_id}} | {{severity}} | {{target_system}} | {{target_file}} | {{target_section}} | UPDATE/ADD/ASK_CONFIRM | {{fix_instruction}} | {{acceptance_criteria}} |

## 9. Project Output Fix Handoff

> Dùng khi finding nhắm vào artifact output của project. Không claim tương thích với `ba-agent-fix-agent` nếu policy target chưa hỗ trợ sửa `.claude/output/[project]`.

| Finding ID | Severity | Project | Target Artifact | Target Section | Action Type | Fix Instruction | Acceptance Criteria | Requires BA/PO Confirm |
|---|---|---|---|---|---|---|---|---|
| {{finding_id}} | {{severity}} | {{project}} | {{target_artifact}} | {{target_section}} | UPDATE/ADD/ASK_CONFIRM | {{fix_instruction}} | {{acceptance_criteria}} | YES/NO |

## 10. Reviewer Notes

- {{note}}
