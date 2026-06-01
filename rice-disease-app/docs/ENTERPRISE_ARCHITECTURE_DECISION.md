# Quyết định kiến trúc doanh nghiệp

## Quyết định

Dự án dùng **Layered Clean Architecture + MVC + Modular Monolith**, gồm:

- JavaFX Desktop Client;
- Spring Boot API làm backend trung tâm;
- Python AI Inference Service;
- Admin Web;
- PostgreSQL, Redis, MinIO/S3.

## Tại sao không chọn microservice ngay từ đầu

Microservice phù hợp khi hệ thống đã có:

- nhiều team độc lập;
- tải lớn và cần scale từng service riêng;
- CI/CD trưởng thành;
- monitoring/logging đầy đủ;
- yêu cầu deploy độc lập liên tục.

Với prototype 2 tháng, microservice đầy đủ sẽ làm tăng chi phí:

- nhiều service phải cấu hình;
- nhiều vấn đề network/auth giữa service;
- test tích hợp phức tạp;
- khó hoàn thành đúng thời hạn.

Vì vậy, cách tối ưu là Spring Boot modular monolith: bên trong vẫn tách module/layer rõ, nhưng deploy đơn giản hơn.

## Tại sao vẫn tách AI service riêng

AI nên tách riêng vì:

- Python phù hợp hơn cho computer vision;
- dễ dùng PyTorch/TensorFlow/OpenCV;
- model có vòng đời khác nghiệp vụ Java;
- có thể dùng GPU/container riêng;
- có thể thay model mà ít ảnh hưởng backend.

Spring Boot chỉ gọi AI service qua internal API, lưu kết quả và quản lý nghiệp vụ.

## Layer trong Spring Boot

```text
controller
  -> application/service
    -> domain
    -> repository
    -> infrastructure adapter
```

Vai trò:

- `controller`: nhận request, validate input cơ bản, trả response.
- `application`: điều phối use case, transaction, quyền truy cập.
- `domain`: khái niệm nghiệp vụ như Scan, Disease, ModelVersion, Feedback.
- `repository`: truy cập PostgreSQL.
- `infrastructure`: gọi AI service, MinIO, Redis, Email.

## Design pattern chính

### MVC

Dùng cho JavaFX và Spring Controller.

Lý do: tách giao diện, điều khiển và dữ liệu; đúng với JavaFX/Spring.

### Service Layer

Dùng để gom nghiệp vụ.

Lý do: controller không bị phình, unit test dễ, nghiệp vụ rõ.

### Repository Pattern

Dùng cho database access.

Lý do: tách persistence khỏi nghiệp vụ, dễ thay đổi query/schema.

### DTO Pattern

Dùng cho API request/response.

Lý do: không lộ entity, kiểm soát field trả về, dễ version API.

### Adapter Pattern

Dùng cho AI service, MinIO/S3, Redis, Email.

Lý do: nghiệp vụ không phụ thuộc chi tiết thư viện/hạ tầng.

### Strategy Pattern

Dùng cho prediction/model selection/recommendation.

Lý do: có thể đổi model hoặc thuật toán gợi ý mà không sửa toàn bộ flow.

### Factory Pattern

Dùng để chọn storage provider, AI client, notification provider theo môi trường.

Lý do: dev/staging/production có thể dùng cấu hình khác nhau.

### Observer/Pub-Sub

Dùng cho WebSocket event scan status.

Lý do: client nhận trạng thái xử lý theo thời gian thực, không phải polling liên tục.

## Ranh giới bảo mật

- Client không gọi trực tiếp AI service.
- AI internal API chỉ cho backend gọi.
- Admin API yêu cầu role admin.
- Upload ảnh phải validate định dạng, dung lượng và rate limit.
- Scan history phải kiểm tra ownership.
- Feedback và ảnh cộng đồng phải qua bước kiểm duyệt trước khi đưa vào training set.

## Hướng mở rộng

Giai đoạn đầu:

- một Spring Boot backend;
- một AI inference service;
- một database PostgreSQL;
- Redis và MinIO dùng Docker.

Khi tăng tải:

- tách queue xử lý scan bất đồng bộ;
- scale AI inference nhiều instance;
- thêm object storage cloud;
- thêm monitoring Prometheus/Grafana;
- tách community hoặc notification nếu thật sự cần.

