# Wireframe Output Checklist

Checklist review wireframe ở góc độ BA output.

## Scope alignment

- Wireframe bám sát solution/URD hiện tại.
- Không thêm flow hoặc feature mới không có source.
- Screen map được tới Use Case hoặc Business Function.

## Screen completeness

- Có màn hình cho happy path chính.
- Có state quan trọng: empty, loading, error, success, disabled, permission denied nếu phù hợp.
- Có modal/drawer/confirmation cho action rủi ro.
- Có copy tiếng Việt rõ nghĩa.

## Interaction clarity

- Button/action có outcome rõ.
- Navigation giữa màn hình rõ.
- Filter/search/sort/pagination nếu có dữ liệu danh sách.
- Form có validation và message tương ứng.

## Role and permission

- UI thể hiện đúng role có quyền.
- Không hiển thị action mà role không được phép dùng.
- Permission denied hoặc hidden/disabled behavior rõ.

## Review findings thường gặp

- Wireframe có nút hành động nhưng URD/SRS không có UC.
- Wireframe thiếu màn hình lỗi/empty state.
- Label dùng thuật ngữ khác URD/SRS.
- Action nguy hiểm thiếu confirmation.
