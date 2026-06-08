# Independent BA Output Review Report — sample-project

## 1. Review Scope

| Trường | Nội dung |
|---|---|
| Project | sample-project |
| Review mode | FULL_PROJECT_REVIEW |
| Thời điểm review | 08/06/2026 |
| Reviewer | ba-output-review-agent |
| Output path | `.claude/output/sample-project` |
| Latest output reviewed | `urd/urd-srs-v3.md` |
| Source Coverage | MEDIUM |

### Reviewed Artifacts

| Nhóm | Artifact | Version/Date | Vai trò trong review | Mức đọc |
|---|---|---|---|---|
| Source | `.claude/input/Draft/campaign-note.md` | 08/06/2026 | PRIMARY source | Full |
| Solution | `solution/solution-v2.md` | v2 | Core context | Full |
| Wireframe | `wireframe/wireframe-v2.md` | v2 | Supporting context | Section |
| URD/SRS | `urd/urd-srs-v3.md` | v3 | Output chính | Full |
| Traceability | `traceability-map.md` | latest | Traceability | Full |

### Source/Input Coverage

| Source | Path | Strength | Read Level | Limitation |
|---|---|---|---|---|
| Campaign note | `.claude/input/Draft/campaign-note.md` | PRIMARY | Full | Không có decision log từ PO |
| Solution v2 | `solution/solution-v2.md` | DERIVED | Full | Do BA Agent sinh |

### Out Of Review Scope

- Không review API/DB/infrastructure chi tiết.
- Không review thiết kế UI trực quan từ ảnh.

## 2. Executive Verdict

**Verdict:** NEEDS_FIX

| Severity | Số lượng |
|---|---:|
| CRITICAL | 1 |
| MAJOR | 1 |
| MINOR | 1 |

**Nhận định tổng quan:**

Bộ output đã có cấu trúc tương đối đầy đủ, nhưng chưa sẵn sàng handoff vì traceability giữa Permission Matrix và Use Case bị đứt ở một chức năng chính. Nếu handoff ngay, Dev sẽ phải tự quyết phân quyền và Tester không có căn cứ viết test phân quyền.

## 3. Context Understanding

| Khía cạnh | Agent hiểu từ artifact |
|---|---|
| Bài toán nghiệp vụ | Quản lý campaign khuyến mại cho nhóm vận hành |
| Actor chính | Admin, Nhân viên vận hành, Quản lý |
| Scope chính | Tạo, duyệt, kích hoạt, tạm dừng campaign |
| Out of scope | Tích hợp kênh gửi SMS nằm ngoài review này |
| Luồng nghiệp vụ chính | Nhân viên tạo campaign, Quản lý duyệt, Admin cấu hình quyền |
| Rule nghiệp vụ quan trọng | Campaign cần được duyệt trước khi kích hoạt |
| Assumption đang dùng | Campaign Active có thể cần khóa một số field |
| Open Question còn tồn tại | Chưa rõ campaign đã kích hoạt có được sửa ngân sách không |

### Context Confidence

**Mức độ tự tin:** MEDIUM

**Lý do:** Có primary note và solution, nhưng thiếu decision log xác nhận rule sửa campaign sau khi kích hoạt.

## 4. Findings

### CRITICAL — Phải sửa trước khi handoff

#### CRITICAL-001 — Thiếu quyền duyệt campaign trong Permission Matrix

- **Artifact:** `urd/urd-srs-v3.md`
- **Location:** `II.3 Permission Matrix`, `III. UC-05 Duyệt campaign`
- **Issue:** UC-05 mô tả actor "Quản lý" thực hiện duyệt campaign, nhưng Permission Matrix không có quyền "Duyệt campaign" cho role này.
- **Evidence:** Function Tree có chức năng "Duyệt campaign"; UC-05 dùng actor "Quản lý"; Permission Matrix chỉ có quyền tạo/sửa/xem campaign.
- **Confidence:** HIGH
- **Source Coverage:** MEDIUM
- **Impact:** Dev không biết có hiển thị action Duyệt cho role Quản lý hay không. Tester không có căn cứ viết test phân quyền cho bước duyệt.
- **Recommendation:** Bổ sung quyền "Duyệt campaign" cho role Quản lý trong Permission Matrix và RBAC Matrix; kiểm tra lại UC-05 và màn hình chi tiết campaign.
- **Suggested Fix Scope:** `II.3`, `II.4`, `UC-05`, screen "Chi tiết campaign".
- **Related artifacts to check:** `traceability-map.md`, `wireframe/wireframe-v2.md`

### MAJOR — Ảnh hưởng đáng kể, nên sửa

#### MAJOR-001 — Chưa rõ rule sửa campaign sau khi đã kích hoạt

- **Artifact:** `urd/urd-srs-v3.md`
- **Location:** `UC-03 Cập nhật campaign`, `IV. Màn hình chỉnh sửa campaign`
- **Issue:** Tài liệu cho phép cập nhật campaign nhưng không nêu trạng thái nào được sửa và field nào bị khóa sau khi campaign kích hoạt.
- **Evidence:** UC-03 chỉ ghi "Người dùng cập nhật thông tin campaign"; screen spec không có behavior theo trạng thái campaign.
- **Confidence:** MEDIUM
- **Source Coverage:** MEDIUM
- **Impact:** Dev phải tự quyết field lock/unlock; Tester không viết được test cho campaign đang chạy.
- **Recommendation:** Bổ sung state-based rule cho campaign `Draft`, `Pending Approval`, `Active`, `Paused`, `Ended`; nêu field nào được sửa ở từng trạng thái.
- **Suggested Fix Scope:** `UC-03`, `IV. Màn hình chỉnh sửa campaign`, business rule section nếu có.
- **Related artifacts to check:** `solution/solution-v2.md`

### MINOR — Cải thiện chất lượng

#### MINOR-001 — Naming role chưa thống nhất

- **Artifact:** `urd/urd-srs-v3.md`
- **Location:** `II.3`, `III`, `IV`
- **Issue:** Tài liệu dùng xen kẽ "Quản lý", "Manager" và "Người phê duyệt" cho cùng một vai trò.
- **Evidence:** Permission Matrix dùng "Manager", UC-05 dùng "Quản lý", screen spec dùng "Người phê duyệt".
- **Confidence:** HIGH
- **Source Coverage:** LOW
- **Impact:** Có thể gây hiểu nhầm khi đối chiếu role giữa permission và UI.
- **Recommendation:** Chọn một tên chuẩn, ưu tiên "Quản lý", và cập nhật toàn bộ artifact liên quan.
- **Suggested Fix Scope:** Toàn bộ role label trong URD/SRS.

## 5. Traceability Assessment

| Chain | Status | Comment |
|---|---|---|
| Input/Research -> Solution -> URD/SRS | WARNING | Source coverage MEDIUM, thiếu decision log |
| Input -> Epic/Story -> Wireframe -> URD/SRS | NOT_APPLICABLE | Project không có backlog |
| Business Function -> Permission -> Use Case -> Screen | FAIL | Chức năng duyệt campaign thiếu permission |
| Open Question -> Assumption -> Final Output | WARNING | Rule sửa campaign active còn mở |

## 6. Handoff Readiness

| Audience | Status | Comment |
|---|---|---|
| PO-review-ready | WITH_CONDITIONS | Cần xác nhận rule sửa campaign active |
| BA-ready | NO | Cần sửa traceability permission |
| Dev-ready | NO | Permission và state rule chưa đủ |
| Test-ready | NO | Thiếu expected result theo trạng thái |
| Final handoff-ready | NO | Còn CRITICAL |

## 7. Recommended Next Action

### Fix ngay

- Sửa CRITICAL-001 trước khi handoff.

### Có thể để version sau

- Chuẩn hóa naming role.

### Cần hỏi PO/stakeholder

- Campaign đã Active có được sửa ngân sách, thời gian chạy hoặc audience không?

## 8. Agent System Fix Handoff

> Không áp dụng trong sample này vì finding nhắm vào project output, không nhắm vào agent/rule/skill.

| Finding ID | Severity | Target Agent System | Target File | Target Section | Action Type | Fix Instruction | Acceptance Criteria |
|---|---|---|---|---|---|---|---|

## 9. Project Output Fix Handoff

| Finding ID | Severity | Project | Target Artifact | Target Section | Action Type | Fix Instruction | Acceptance Criteria | Requires BA/PO Confirm |
|---|---|---|---|---|---|---|---|---|
| CRITICAL-001 | CRITICAL | sample-project | `urd/urd-srs-v3.md` | `II.3`, `II.4`, `UC-05` | UPDATE | Bổ sung quyền duyệt campaign cho role Quản lý và đồng bộ UC/screen liên quan | Permission, RBAC, UC và screen đều có quyền duyệt campaign nhất quán | NO |
| MAJOR-001 | MAJOR | sample-project | `urd/urd-srs-v3.md` | `UC-03`, `IV. Màn hình chỉnh sửa campaign` | ASK_CONFIRM | Xác nhận rule sửa campaign Active trước khi cập nhật tài liệu | Rule state-based được PO xác nhận hoặc ghi `[Cần xác nhận]` rõ | YES |

## 10. Reviewer Notes

- Sample này minh họa source coverage MEDIUM; nếu không có primary source, không nên kết luận chắc về business correctness.
