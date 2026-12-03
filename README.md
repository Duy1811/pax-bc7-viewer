# PAX Sprite Analyzer V1.2

Công cụ web tiếng Việt để giải mã và phân tích 7 Atlas BC7 của PAX Studio. Chạy trong trình duyệt iPhone; tệp BC7 được xử lý cục bộ.

## Sử dụng trên iPhone

1. Mở GitHub Pages: https://duy1811.github.io/pax-bc7-viewer/
2. Chọn tệp .bc7 tương ứng trong ứng dụng Tệp.
3. Nhấn **Giải mã và phân tích**.
4. Chọn nền caro, trắng, đen hoặc xám để kiểm tra vùng trong suốt.
5. Bật/tắt từng kênh Đỏ (R), Lục (G), Lam (B) và Alpha.
6. Kéo thanh phóng to từ 1× đến 8×. Vùng ảnh có thể cuộn khi phóng lớn.
7. Nhấn **Lưu PNG đang xem** để lưu hình đang hiển thị ở độ phân giải pixel gốc.
8. Nhấn **Tải báo cáo phân tích (.txt)** để xuất thống kê của Atlas.
9. Trong **Phát hiện vùng hình (Sprite)**, đặt ngưỡng Alpha và diện tích tối thiểu, rồi nhấn **Phát hiện vùng**.
10. Xem tọa độ X/Y, chiều rộng/cao và số pixel của từng vùng; có thể tải PNG cắt theo khung chữ nhật của vùng hoặc xuất danh sách vùng thành TXT.

## Thống kê

Báo cáo gồm tổng số điểm ảnh, điểm ảnh trong suốt hoàn toàn, điểm ảnh có độ đục, pixel gần trắng, pixel gần đen, pixel có sắc màu và Alpha bán trong suốt.

Các ngưỡng thống kê: gần trắng RGB ≥ 245; gần đen RGB ≤ 10; pixel có sắc màu khi chênh lệch kênh RGB lớn hơn 24.

## Phân tích vùng hình — V1.2

- Chọn liên thông 4 hướng hoặc 8 hướng trên mặt nạ Alpha.
- Ngưỡng Alpha và diện tích tối thiểu có thể điều chỉnh.
- Đo tọa độ X/Y, chiều rộng/cao, số hàng/cột có pixel, số pixel lớn nhất trên một hàng/cột và mật độ pixel trong khung.
- Ước lượng số pixel trong suốt bị bao kín trong khung (lỗ kín), bằng dò liên thông 4 hướng từ biên ngoài.
- Tạo ảnh Atlas có khung và số thứ tự vùng; xuất báo cáo TXT chi tiết; tải từng vùng theo khung chữ nhật PNG.

**Giới hạn quan trọng:** vùng liên thông không đồng nghĩa chắc chắn với một sprite. Hai sprite chạm nhau có thể bị gộp; một sprite rời có thể bị chia thành nhiều vùng. Số pixel lỗ kín là chỉ số hình học, không phải xác định lỗ của mô hình 3D hay cấu trúc Unity. Công cụ không đọc Sprite metadata, pivot, mesh hoặc UV.

## Quyền riêng tư

Tệp .bc7 được đọc và xử lý cục bộ trong trình duyệt. Không có mã tải Atlas lên máy chủ. Trang cần Internet để tải thư viện giải mã từ esm.sh.

## Bộ giải mã

[tex-decoder 2.0.0](https://github.com/hearhellacopters/tex-decoder), MIT License. API: decodeBC7(Uint8Array, width, height).

## Giới hạn

- Công cụ giải mã BC7 dạng tuyến tính; chưa xác minh mọi biến thể/swizzle Unity.
- Thống kê được tính từ dữ liệu RGBA sau giải mã, không xác định ngữ nghĩa của từng vùng texture.
- Ảnh giải mã thành công chưa chứng minh cách Unity ghép hoặc hiển thị texture trong game.
- Không chứa tài nguyên game thương mại; người dùng tự chọn tệp trên thiết bị.
