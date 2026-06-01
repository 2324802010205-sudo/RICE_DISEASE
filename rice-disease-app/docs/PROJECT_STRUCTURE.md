# Cấu trúc dự án

Tài liệu này giải thích mỗi thư mục sẽ làm gì. Hiện tại các thư mục là skeleton, chưa chứa code triển khai.

## Tổng quan

```text
rice-disease-app/
  rice-client/
  rice-server/
  rice-ai/
  rice-admin-web/
  rice-shared/
  deploy/
  testing/
  docs/
```

## rice-client

Ứng dụng desktop JavaFX cho người dùng cuối.

Sẽ chứa:

- màn hình đăng nhập/đăng ký;
- màn hình quét ảnh bệnh lúa;
- màn hình kết quả dự đoán;
- lịch sử quét;
- gửi feedback đúng/sai;
- cache dữ liệu gần nhất khi mạng yếu.

Không nên chứa nghiệp vụ phức tạp. Client chỉ gọi API, validate cơ bản và hiển thị trạng thái.

## rice-server

Spring Boot API trung tâm của hệ thống.

Sẽ chứa:

- authentication/authorization;
- upload ảnh;
- gọi AI service;
- lưu scan history;
- quản lý disease knowledge base;
- community post/comment/report;
- admin dashboard;
- audit log;
- rate limit;
- model version registry.

Đây là module quan trọng nhất vì nó giữ nghiệp vụ doanh nghiệp và kiểm soát dữ liệu.

## rice-ai

AI inference service bằng Python.

Sẽ chứa:

- preprocess ảnh;
- load model active;
- predict bệnh;
- trả confidence/model version/latency;
- batch predict;
- training/evaluation pipeline ở giai đoạn sau.

Service này không xử lý phân quyền người dùng và không public trực tiếp ra client.

## rice-admin-web

Giao diện admin để quản trị hệ thống.

Sẽ chứa:

- dashboard;
- quản lý user;
- duyệt bài viết cộng đồng;
- duyệt feedback;
- quản lý disease knowledge base;
- quản lý model version;
- xem log và thống kê scan.

## rice-shared

Chứa contract dùng chung nếu cần giữa các module Java.

Sẽ chứa:

- DTO chung;
- constant;
- event name;
- enum trạng thái.

Không nên đưa nghiệp vụ vào đây để tránh shared module phình to.

## deploy

Tài liệu và cấu hình triển khai.

Sẽ chứa:

- Docker Compose cho local/staging;
- Kubernetes manifest nếu triển khai cloud;
- cấu hình PostgreSQL, Redis, MinIO;
- checklist môi trường.

## testing

Tài liệu và dữ liệu test.

Sẽ chứa:

- request mẫu cho API;
- ảnh mẫu;
- kịch bản test performance;
- test case nghiệp vụ;
- checklist bảo mật.

## docs

Tài liệu kiến trúc, API, kế hoạch phát triển, quyết định kỹ thuật và kế hoạch task.

