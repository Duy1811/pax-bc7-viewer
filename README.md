# PAX BC7 Viewer

Công cụ web tiếng Việt để giải mã và xem trước 7 Atlas BC7 đã được PAX Studio xuất từ bản cài đặt Unity.

## Sử dụng trên iPhone

1. Mở trang GitHub Pages.
2. Chọn tệp .bc7 tương ứng trong ứng dụng Tệp.
3. Nhấn **Giải mã và xem ảnh**.
4. Nhấn **Lưu ảnh PNG** để lưu kết quả.

Mỗi Atlas có một kích thước và tên tệp cố định; công cụ kiểm tra kích thước dữ liệu trước khi giải mã.

## Quyền riêng tư

Tệp .bc7 được đọc và xử lý cục bộ trong trình duyệt. Không có mã tải tệp lên máy chủ. Trang cần Internet để tải thư viện giải mã từ esm.sh.

## Bộ giải mã

[tex-decoder 2.0.0](https://github.com/hearhellacopters/tex-decoder), MIT License. BC7 decoder API: decodeBC7(Uint8Array, width, height).

## Giới hạn

- Đây là công cụ xem dữ liệu BC7 dạng tuyến tính; chưa xác minh việc xử lý mọi biến thể/swizzle Unity.
- Ảnh giải mã thành công chưa tự chứng minh cách Unity hiển thị texture trong game.
- Không chứa tài nguyên game thương mại; người dùng tự chọn tệp trên thiết bị.
