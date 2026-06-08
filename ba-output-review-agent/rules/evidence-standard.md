# Evidence Standard

Rule này định nghĩa thế nào là evidence tốt trong review report của `ba-output-review-agent`.

## Mục tiêu

Review comment phải đủ sắc để BA/PO/Dev/Tester hành động được. Không chấp nhận nhận xét chung chung.

## Finding bắt buộc có

Mỗi finding phải có đủ:

- `Artifact`: file hoặc nhóm file bị ảnh hưởng.
- `Location`: section, heading, bảng, UC ID, screen ID hoặc anchor cụ thể.
- `Issue`: vấn đề là gì.
- `Evidence`: bằng chứng từ artifact.
- `Confidence`: mức tự tin của finding.
- `Source Coverage`: mức bao phủ source/input gốc liên quan.
- `Impact`: ảnh hưởng tới BA/PO/Dev/Tester.
- `Recommendation`: nên sửa thế nào.
- `Suggested Fix Scope`: chỉ rõ phạm vi sửa.
- `Related artifacts to check`: artifact cần đối chiếu sau khi sửa.

## Good evidence

Evidence tốt có một hoặc nhiều dạng:

### 1. Direct evidence

Chỉ ra vị trí cụ thể trong một artifact.

```text
Artifact: urd/urd-srs-v2.md
Location: II.3 Permission Matrix
Evidence: Role "Nhân viên CSKH" không có quyền "Hủy yêu cầu", trong khi UC-03 mô tả actor này thực hiện hủy yêu cầu.
```

### 2. Cross-artifact evidence

Đối chiếu giữa nhiều artifact.

```text
Evidence: Solution mô tả flow phê duyệt gồm bước "Trưởng bộ phận duyệt", nhưng URD/SRS Section III chỉ có UC cho Nhân viên tạo yêu cầu và Admin xử lý, không có UC cho Trưởng bộ phận.
```

### 3. Traceability evidence

Chỉ ra link bị đứt.

```text
Evidence: Function Tree có chức năng "Quản lý campaign", nhưng Permission Matrix không có dòng tương ứng và Section IV không có màn hình quản lý campaign.
```

### 4. Readiness evidence

Chỉ ra điều Dev/Test không thể quyết.

```text
Evidence: Screen spec ghi "hiển thị lỗi khi dữ liệu không hợp lệ" nhưng không nêu rule nào không hợp lệ và message cụ thể là gì.
```

## Bad evidence

Không chấp nhận:

```text
Tài liệu chưa rõ.
Cần bổ sung edge case.
Permission chưa đầy đủ.
Flow hơi mơ hồ.
Nên viết chi tiết hơn.
```

Các câu trên chỉ được dùng nếu đi kèm artifact, location, impact và recommendation cụ thể.

## Quote policy

- Không quote dài nguyên section.
- Chỉ quote cụm ngắn đủ làm bằng chứng.
- Ưu tiên paraphrase chính xác.

## Impact quality

Impact phải nói rõ ảnh hưởng đến ai:

| Audience | Impact tốt |
|---|---|
| PO | Không đủ căn cứ sign-off scope |
| BA | Không biết cần hỏi stakeholder điểm nào |
| Dev | Phải tự quyết rule/permission/status |
| Tester | Không viết được test case hoặc expected result |
| Support/Operation | Không có hướng xử lý exception/process |

## Recommendation quality

Recommendation tốt phải:

- Nêu sửa ở section nào.
- Nêu nội dung cần bổ sung hoặc đồng bộ.
- Không yêu cầu viết lại toàn bộ nếu chỉ lỗi cục bộ.
- Không tự thêm nghiệp vụ mới nếu chưa có evidence.

Ví dụ tốt:

```text
Bổ sung role "Trưởng bộ phận" vào Permission Matrix và RBAC Matrix; thêm UC riêng cho bước duyệt hoặc cập nhật UC hiện tại để actor/permission khớp. Nếu role này không thuộc scope, cần ghi rõ Out of Scope và sửa lại solution.
```

## Severity evidence threshold

### CRITICAL

Phải có evidence cho thấy output không thể handoff hoặc có khả năng sai nghiệp vụ chính.

### MAJOR

Phải có evidence cho thấy Dev/Test/PO sẽ gặp ambiguity đáng kể.

### MINOR

Có thể dựa trên readability/format/naming, nhưng vẫn phải chỉ location.

## Confidence

Mỗi finding bắt buộc có confidence:

- `HIGH`: evidence rõ từ artifact.
- `MEDIUM`: evidence có nhưng cần confirm thêm.
- `LOW`: chỉ là dấu hiệu rủi ro, nên ghi thành Open Question hoặc Reviewer Note, không escalate.

Không đưa finding `LOW` vào section Findings. Finding confidence `LOW` phải chuyển thành:

- Open Question.
- Reviewer Note.
- Limitation.

Không đưa finding `LOW` thành `CRITICAL` hoặc `MAJOR`.

## Source Coverage

Mỗi finding bắt buộc có source coverage:

- `HIGH`: có primary source và derived source liên quan.
- `MEDIUM`: có derived source hoặc source một phần.
- `LOW`: chỉ có output cuối hoặc source không đọc được.

Rule:

- Finding business correctness cần `Source Coverage` tối thiểu `MEDIUM`.
- Finding `CRITICAL` cần `Confidence = HIGH`, trừ trường hợp issue là thiếu source/context.
- Nếu `Source Coverage = LOW`, không kết luận "BA Agent hiểu sai input"; chỉ ghi limitation hoặc Open Question.
