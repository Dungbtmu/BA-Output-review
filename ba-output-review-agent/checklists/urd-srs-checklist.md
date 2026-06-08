# URD/SRS Output Checklist

Checklist review chất lượng URD/SRS ở góc độ output toàn project.

## Structure

- Có đủ các section bắt buộc: I, II.1, II.2, II.3, II.4, II.5, III, IV, C.
- Section không chỉ có placeholder.
- `[Cần xác nhận]` được liệt kê và phân loại rõ.
- Version file, header và version history khớp nhau.

## Business correctness

- Mục tiêu tài liệu khớp input/solution.
- Scope không tự mở rộng.
- Out of scope rõ.
- Actor chính không bị mất.
- Thuật ngữ nghiệp vụ nhất quán.

## Workflow

- Workflow có happy path và exception quan trọng.
- Decision point có điều kiện rõ.
- Luồng lỗi không bị bỏ trống.
- Nếu có approval, trạng thái duyệt/từ chối/quay lại được mô tả.

## Function tree

- Chức năng lá đủ cụ thể.
- Không trộn nhóm chức năng với action cụ thể.
- Tên chức năng khớp Permission, UC và Screen.

## Permission and RBAC

- Role trong Permission Matrix khớp Actor trong UC.
- Mỗi chức năng lá có quyền tương ứng.
- Không có quyền xuất hiện trong screen nhưng thiếu trong Permission Matrix.
- Role admin/system/staff/customer không bị dùng lẫn.

## Use Case

- Mỗi UC có Actor, Trigger, Precondition, Main Flow, Alternative/Exception, Postcondition.
- Main Flow đủ bước user/system.
- Alternative flow có expected result.
- Validation và error message không mơ hồ.
- UC trace được tới Business Function và Screen.

## Screen Spec

- Mỗi màn hình có mục đích, actor, entry point.
- Action/button có behavior rõ.
- Field có rule bắt buộc, format, default, validation.
- Có empty/loading/error/success state nếu phù hợp.
- Message đủ cụ thể để Tester kiểm tra.

## Non-functional

- Có tiêu chí đo được.
- Không viết chung chung như "nhanh", "dễ dùng", "bảo mật cao" nếu không có tiêu chí.
- Không bịa architecture/API/DB khi input không có.

## Data, reporting and notification readiness

- Có mô tả dữ liệu nghiệp vụ cần capture/hiển thị/xuất báo cáo ở mức BA, không đi sâu DB schema.
- Report/dashboard/export nếu có trong scope phải có actor, filter, chỉ số, kỳ dữ liệu và expected output.
- Notification nếu có phải nêu kênh, trigger, recipient, nội dung message và trạng thái gửi.
- Audit log nếu nghiệp vụ cần truy vết phải nêu action nào cần log, ai xem log và mục đích nghiệp vụ.

## Operational readiness

- Có mô tả flow vận hành/support cho exception quan trọng nếu user nội bộ cần xử lý.
- Có hướng xử lý pending/failed/expired state nếu nghiệp vụ có trạng thái kéo dài.
- Có as-is/migration impact nếu output đề cập dữ liệu/hệ thống cũ.
- Có ownership hoặc escalation ở mức nghiệp vụ cho trường hợp lỗi quy trình.

## Common findings

- UC có actor nhưng Permission không có role đó.
- Screen có action nhưng không có UC tương ứng.
- Function Tree có chức năng nhưng Section IV thiếu screen.
- Open question critical còn mở nhưng tài liệu claim ready.
- Validation chỉ ghi "dữ liệu hợp lệ" mà không nêu rule.
- Report/notification/audit log xuất hiện trong scope nhưng thiếu trigger hoặc expected result.
- NFR chỉ ghi định tính, không có tiêu chí đo được.
