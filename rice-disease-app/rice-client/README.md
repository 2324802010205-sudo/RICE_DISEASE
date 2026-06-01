# rice-client

Module JavaFX desktop app cho người dùng cuối.

## Sẽ làm gì

- Đăng nhập, đăng ký, quên mật khẩu.
- Upload/chụp ảnh lá lúa.
- Hiển thị kết quả dự đoán bệnh.
- Hiển thị lịch sử scan.
- Gửi feedback đúng/sai về kết quả AI.
- Cache dữ liệu gần nhất để trải nghiệm tốt hơn khi mạng yếu.

## Nguyên tắc

- Không gọi trực tiếp AI service.
- Không chứa nghiệp vụ doanh nghiệp phức tạp.
- Chỉ gọi Spring Boot API và hiển thị trạng thái rõ ràng.

