# deploy

Thư mục cho tài liệu và cấu hình triển khai.

## Sẽ làm gì

- Docker Compose cho môi trường local/staging.
- Cấu hình PostgreSQL, Redis, MinIO.
- Cấu hình container cho backend, AI service, admin.
- Kubernetes manifest nếu triển khai cloud.
- Checklist biến môi trường và secret.

## Nguyên tắc

- Tách cấu hình theo môi trường.
- Không commit secret thật.
- Có tài liệu rõ để người khác chạy lại được.

