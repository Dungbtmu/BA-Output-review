# Solution Output Checklist

Checklist review solution artifact.

## Problem-solution fit

- Solution giải đúng pain/problem từ input.
- Không nhảy sang implementation technical quá sớm.
- Scope và out of scope rõ.
- Có trade-off nếu có nhiều hướng xử lý.

## Flow

- User flow có trigger, actor, action, system response, outcome.
- Exception và edge case chính được nêu.
- State transition rõ nếu entity có trạng thái.
- External dependency được mô tả ở mức nghiệp vụ.

## Role and stakeholder

- Stakeholder/actor không bị thiếu.
- Role chịu trách nhiệm trong từng bước rõ.
- Approval/escalation flow rõ nếu có.

## Risk and assumption

- Assumption explicit.
- Risk có business impact và mitigation.
- Open question critical được tách riêng.

## Downstream readiness

- Đủ input để tạo wireframe.
- Đủ input để viết URD/SRS.
- Không để Dev/Test phải tự đoán business rule.

## Operational and data readiness

- Có nêu nhu cầu reporting/dashboard/export nếu liên quan tới bài toán.
- Có nêu notification/audit/support flow ở mức nghiệp vụ nếu có tác động vận hành.
- Có nêu migration/as-is impact nếu solution thay đổi quy trình hoặc dữ liệu đang chạy.
- Có tiêu chí NFR đo được ở mức BA nếu solution claim performance, availability, auditability hoặc security.
