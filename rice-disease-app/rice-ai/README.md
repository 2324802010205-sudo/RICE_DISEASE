# rice-ai

Module AI service cho phát hiện bệnh cây lúa từ ảnh.

## Sẽ làm gì

- Nhận request predict từ Spring Boot backend.
- Kiểm tra ảnh đầu vào.
- Preprocess ảnh.
- Load model active.
- Trả kết quả dự đoán, confidence, latency và model version.
- Hỗ trợ batch predict ở giai đoạn sau.
- Chuẩn bị pipeline train/evaluate model mới.

## Nguyên tắc

- Chỉ expose internal API cho backend.
- Không xử lý user session hay phân quyền người dùng cuối.
- Mọi kết quả phải đi kèm model version để audit và rollback.

