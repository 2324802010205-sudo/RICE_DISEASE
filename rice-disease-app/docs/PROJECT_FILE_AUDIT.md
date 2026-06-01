# Audit file dự án

Mục tiêu của file này là kiểm tra skeleton hiện tại đã đủ cho một prototype doanh nghiệp chưa.

## Kết luận

Skeleton hiện tại đã đủ cho hướng triển khai 2 tháng nếu phạm vi là:

- JavaFX desktop app cho người dùng;
- Spring Boot backend làm trung tâm nghiệp vụ;
- Python AI service cho inference/training;
- Admin web để quản trị;
- PostgreSQL, Redis, MinIO/S3;
- test API, test performance, test bảo mật;
- quy trình phát triển model từ ảnh người dùng/cộng đồng.

Không nên thêm quá nhiều file nhỏ hơn ở giai đoạn này, vì skeleton sẽ bị loãng. Các file hiện tại đã chia theo đúng boundary nghiệp vụ.

## Nhóm file bắt buộc cho MVP

### Backend

Cần có:

- application entrypoint;
- controller cho auth, user, scan, disease, feedback, admin;
- application service cho use case;
- domain entity;
- repository;
- DTO;
- security;
- infrastructure adapter;
- exception handler;
- migration database;
- test backend.

Hiện tại đã có đủ nhóm này.

### Client JavaFX

Cần có:

- app entrypoint;
- controller cho login, register, scan, result, history, profile, community;
- service phía client;
- API client;
- model hiển thị;
- FXML/CSS;
- test placeholder.

Hiện tại đã có đủ nhóm này cho prototype.

### AI service

Cần có:

- app entrypoint;
- predict route;
- preprocess service;
- inference service;
- model registry;
- dataset manifest;
- training/evaluation scripts;
- AI test;
- Dockerfile.

Hiện tại đã có đủ skeleton cho inference và vòng đời model.

### Admin web

Cần có:

- dashboard;
- user management;
- scan management;
- feedback moderation;
- model management;
- dataset review;
- community moderation;
- disease management;
- shared components;
- API service;
- types/hooks;
- Dockerfile.

Hiện tại đã có đủ file placeholder cho admin MVP và phần mở rộng dữ liệu/model.

## Nhóm file doanh nghiệp nên có

### CI/CD

Đã có:

- `.github/workflows/ci.yml`

Mục đích:

- sau này chạy test, build backend, build client/admin, kiểm tra AI service.

### Deployment

Đã có:

- Docker Compose;
- Dockerfile backend;
- Dockerfile AI;
- Dockerfile admin;
- Kubernetes placeholder;
- monitoring placeholder.

Mục đích:

- chạy local/staging;
- có đường nâng cấp production;
- không khóa dự án vào một máy cá nhân.

### Testing

Đã có:

- API test placeholder;
- HTTP request mẫu;
- performance test placeholder;
- fixture/disease label placeholder;
- test source cho backend/client/AI.

Mục đích:

- đo được hệ thống nhanh hay chậm bằng số liệu;
- test được bảo mật và nghiệp vụ;
- có ảnh/dữ liệu cố định cho demo.

## Các file được thêm sau audit

Các nhóm được bổ sung để skeleton kín hơn:

- community: post, comment, reaction, report;
- dataset/model lifecycle: dataset item, user consent, model version service, dataset review service;
- mapper/validator/event;
- config môi trường: dev, test, prod;
- test folder cho backend, client, AI;
- Dockerfile và monitoring;
- CI workflow;
- docs chuyên biệt: API contract, database design, security checklist, testing strategy, deployment guide;
- diagram placeholder.

## Những thứ chưa cần tạo ngay

Chưa cần tạo thêm ở giai đoạn này:

- module notification riêng;
- service payment;
- service recommendation riêng;
- microservice gateway;
- service discovery;
- event streaming Kafka;
- multi-tenant billing;
- mobile app module.

Lý do: các phần này làm tăng độ phức tạp nhưng chưa phục vụ trực tiếp MVP phát hiện bệnh cây lúa.

## Đánh giá cuối

Nếu mục tiêu là đồ án/prototype nghiêm túc trong 2 tháng, skeleton hiện tại là hợp lý:

- không quá ít để thiếu tính doanh nghiệp;
- không quá nhiều để thành kiến trúc rỗng;
- có đường phát triển model từ dữ liệu cộng đồng;
- có test/deploy/docs đủ để giải thích khi bảo vệ dự án.

