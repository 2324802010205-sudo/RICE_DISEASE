# rice-server

Module Spring Boot API trung tâm.

## Sẽ làm gì

- Xác thực, phân quyền, JWT.
- Quản lý user/profile.
- Nhận upload ảnh scan.
- Lưu ảnh vào MinIO/S3.
- Gọi AI service nội bộ để dự đoán.
- Lưu lịch sử scan, kết quả, model version.
- Quản lý disease knowledge base.
- Quản lý community post/comment/report.
- Cung cấp API admin.
- Audit log, rate limit, validation, error handling.

## Vai trò doanh nghiệp

Đây là nơi giữ nghiệp vụ chính và bảo vệ dữ liệu. Client và admin đều đi qua server, không đi thẳng vào database hoặc AI service.

