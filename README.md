# Wedding Invitation Clone

Bản clone giao diện thiệp cưới từ mẫu Cinelove bằng HTML/CSS/JavaScript thuần.

## Chạy dự án

- Mở `index.html` để xem thiệp cưới
- Mở `admin.html` để quản trị nội dung, ảnh và danh sách RSVP
- Có thể dùng VS Code Live Server để thao tác thuận tiện hơn

## Thành phần đã dựng

- Hero (Save our date + tên cô dâu/chú rể)
- Thông tin gia đình hai bên
- Câu chuyện tình yêu
- Timeline buổi lễ
- Countdown đến thời gian tổ chức
- Album ảnh
- Form xác nhận tham dự (RSVP)
- Tối ưu responsive mobile
- Hiệu ứng xuất hiện theo cuộn trang + hover nhẹ cho ảnh/thẻ
- Trang quản lý nội dung và ảnh
- Bảng quản lý người đã gửi RSVP

## Quản lý dữ liệu

- Dữ liệu hiển thị trên thiệp và RSVP được lưu bằng `localStorage`
- Chỉnh sửa ở `admin.html` sẽ cập nhật lại khi mở `index.html`
- Nút “Khôi phục mặc định” trả về nội dung ban đầu
- Nút “Xóa toàn bộ” trong admin sẽ xóa danh sách RSVP

## Ghi chú

- Ảnh mặc định đang dùng URL từ mẫu để mô phỏng giao diện.
- Nếu mở bằng `file://`, dữ liệu vẫn hoạt động trên cùng trình duyệt.
