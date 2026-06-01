# Thiết kế prototype: Ứng dụng phát hiện bệnh cây lúa bằng hình ảnh

## 1. Nhận xét tổng quan

Sơ đồ hiện tại đã khá đầy đủ cho một prototype có định hướng doanh nghiệp:

- Có client desktop JavaFX cho người dùng cuối.
- Có server API Spring Boot làm trung tâm nghiệp vụ.
- Có AI service Python Flask/PyTorch tách riêng phần dự đoán mô hình.
- Có admin web để quản trị dữ liệu, người dùng, bài viết, thống kê.
- Có PostgreSQL cho dữ liệu quan hệ, Redis cho cache/rate limit/session, MinIO/S3 cho ảnh và model file.
- Có WebSocket để cập nhật trạng thái xử lý nhanh hơn polling.

Điểm cần chỉnh để thực tế hơn:

- Không nên để client gọi trực tiếp AI service. Client nên gọi Spring Boot API, server gọi AI service nội bộ để kiểm soát xác thực, log, quota, retry, lưu lịch sử.
- AI service nên được xem là service hạ tầng/inference, không chứa nghiệp vụ người dùng.
- Admin web không nên gọi AI service trực tiếp, trừ các API nội bộ đã được bảo vệ.
- Với prototype, không cần microservice quá sớm. Nên dùng modular monolith ở Java server, tách module rõ, sau này mới tách service nếu tải thật sự lớn.
- Cần bổ sung audit log, version model, feedback loop và cách kiểm thử hiệu năng vì bài toán AI không chỉ là trả kết quả đúng mà còn phải đo latency, throughput, độ ổn định.

## 2. Kiến trúc đề xuất

Kiến trúc phù hợp: **Layered Clean Architecture + MVC + Multi-module Maven**.

Luồng chính:

1. JavaFX client gửi ảnh lên Spring Boot API.
2. Spring Boot xác thực người dùng, kiểm tra rate limit, lưu ảnh vào MinIO/S3.
3. Spring Boot gọi AI service để predict.
4. AI service preprocess ảnh, chạy model inference, trả kết quả bệnh, độ tin cậy, gợi ý xử lý.
5. Spring Boot lưu lịch sử quét, model version, metadata, response.
6. Client nhận kết quả qua REST hoặc nhận trạng thái qua WebSocket nếu xử lý bất đồng bộ.

Lý do chọn kiến trúc này:

- Dễ bảo trì với Java: controller, service/application, domain, repository, infrastructure rõ ràng.
- Phù hợp prototype nhưng không khóa đường mở rộng sau này.
- Tách AI ra khỏi Java server vì ecosystem huấn luyện/inference ảnh trong Python mạnh hơn Java.
- Dễ triển khai dần: ban đầu chạy local Docker Compose, sau này chuyển cloud/Kubernetes.
- Đúng thực tế doanh nghiệp: API trung tâm, có bảo mật, log, storage, migration, test, admin, monitoring.

## 3. Cấu trúc thư mục đã tạo

```text
rice-disease-app/
  rice-client/
    src/main/java/com/rice/client/
      app/
      controller/
      service/
      http/
      model/
      util/
    src/main/resources/
      fxml/
      css/
      images/

  rice-server/
    src/main/java/com/rice/server/
      config/
      controller/
      application/
      domain/
      infrastructure/
      repository/
      security/
      dto/
      exception/
    src/main/resources/db/migration/

  rice-ai/
    app/
    model/
    service/
    route/
    dataset/

  rice-admin-web/
    pages/
    components/
    services/

  rice-shared/
    dto/
    constant/
    event/

  deploy/
    docker/
    k8s/

  testing/
    api/
    performance/
    fixtures/

  docs/
```

Vai trò từng phần:

- `rice-client`: JavaFX desktop app cho nông dân/kỹ thuật viên.
- `rice-server`: Spring Boot API, xử lý nghiệp vụ, bảo mật, lưu lịch sử, quản trị.
- `rice-ai`: Flask/FastAPI service cho inference và training pipeline.
- `rice-admin-web`: giao diện admin để quản lý người dùng, bệnh, bài viết, dữ liệu scan.
- `rice-shared`: DTO, constant, event contract dùng chung nếu cần đồng bộ contract giữa module Java.
- `deploy`: cấu hình triển khai Docker/Kubernetes.
- `testing`: dữ liệu mẫu, test API, test hiệu năng, kịch bản kiểm thử thực tế.
- `docs`: tài liệu kiến trúc, API, test plan.

## 4. Design pattern nên dùng trong Java

### MVC

Dùng cho JavaFX client và Spring Boot controller.

- View: FXML/CSS.
- Controller: nhận sự kiện UI hoặc HTTP request.
- Model/DTO: dữ liệu hiển thị và dữ liệu trao đổi.

Lý do: dễ hiểu, đúng với JavaFX/Spring, tách giao diện khỏi xử lý nghiệp vụ.

### Service Layer

Dùng trong `rice-server/application`.

Ví dụ nghiệp vụ:

- đăng ký, đăng nhập;
- upload ảnh;
- tạo yêu cầu dự đoán;
- lưu lịch sử quét;
- gửi feedback;
- thống kê admin.

Lý do: controller mỏng, nghiệp vụ tập trung, dễ test unit.

### Repository Pattern

Dùng trong `rice-server/repository`.

Lý do: tách truy vấn database khỏi nghiệp vụ, dễ thay PostgreSQL/JPA query mà không ảnh hưởng controller/service.

### DTO Pattern

Dùng trong `rice-server/dto` và `rice-shared/dto`.

Lý do: không trả entity trực tiếp ra API, tránh lộ field nhạy cảm, dễ version hóa API.

### Strategy Pattern

Dùng cho phần dự đoán bệnh và gợi ý xử lý.

Ví dụ:

- `RiceDiseasePredictionStrategy`
- `FallbackPredictionStrategy`
- `BatchPredictionStrategy`

Lý do: sau này có thể đổi model CNN sang YOLO/ViT/ensemble mà không sửa luồng nghiệp vụ chính.

### Factory Pattern

Dùng để tạo client gọi AI service hoặc storage provider.

Ví dụ:

- local storage khi dev;
- MinIO khi staging;
- S3 khi production.

Lý do: thay môi trường triển khai không làm rối service nghiệp vụ.

### Adapter Pattern

Dùng cho tích hợp bên ngoài:

- AI service adapter;
- email adapter;
- object storage adapter;
- notification adapter.

Lý do: hệ thống Java không phụ thuộc trực tiếp chi tiết Flask, SMTP, MinIO/S3.

### Observer/Pub-Sub

Dùng cho WebSocket/event cập nhật trạng thái scan.

Lý do: client nhận trạng thái `UPLOADED`, `PROCESSING`, `DONE`, `FAILED` theo thời gian thực.

## 5. Thiết kế API

Base URL:

```text
/api/v1
```

Quy ước response:

```json
{
  "success": true,
  "message": "OK",
  "data": {},
  "errorCode": null,
  "timestamp": "2026-05-31T10:00:00+07:00"
}
```

### 5.1 Authentication

| Method | Endpoint | Mục đích | Auth |
|---|---|---|---|
| POST | `/auth/register` | Đăng ký tài khoản | No |
| POST | `/auth/login` | Đăng nhập, trả access token/refresh token | No |
| POST | `/auth/refresh` | Làm mới token | Refresh token |
| POST | `/auth/logout` | Đăng xuất | User |
| POST | `/auth/forgot-password` | Gửi email đặt lại mật khẩu | No |
| POST | `/auth/reset-password` | Đặt lại mật khẩu | Reset token |
| POST | `/auth/otp/send` | Gửi OTP email | No/User |
| POST | `/auth/otp/verify` | Xác thực OTP | No/User |

### 5.2 User profile

| Method | Endpoint | Mục đích | Auth |
|---|---|---|---|
| GET | `/users/me` | Lấy hồ sơ cá nhân | User |
| PUT | `/users/me` | Cập nhật tên, avatar, vùng trồng | User |
| PUT | `/users/me/password` | Đổi mật khẩu | User |
| GET | `/users/me/stats` | Thống kê số lần quét, bệnh thường gặp | User |

### 5.3 Disease scan

| Method | Endpoint | Mục đích | Auth |
|---|---|---|---|
| POST | `/scans` | Upload ảnh và tạo yêu cầu quét | User |
| GET | `/scans/{scanId}` | Lấy chi tiết kết quả quét | User |
| GET | `/scans` | Lịch sử quét của người dùng | User |
| DELETE | `/scans/{scanId}` | Xóa lịch sử quét | User |
| POST | `/scans/{scanId}/feedback` | Gửi phản hồi đúng/sai | User |
| GET | `/scans/{scanId}/events` | Theo dõi trạng thái bằng SSE nếu không dùng WebSocket | User |

Request upload:

```text
POST /api/v1/scans
Content-Type: multipart/form-data

file: rice_leaf.jpg
location: optional
note: optional
```

Response:

```json
{
  "success": true,
  "data": {
    "scanId": "SCAN-20260531-0001",
    "status": "DONE",
    "imageUrl": "https://storage.example/scans/image.jpg",
    "prediction": {
      "diseaseCode": "BLAST",
      "diseaseName": "Đạo ôn",
      "confidence": 0.94,
      "severity": "MEDIUM",
      "modelVersion": "rice-disease-v1.0.0",
      "recommendation": "Theo dõi ruộng, loại bỏ lá bệnh nặng, dùng thuốc theo khuyến cáo địa phương."
    }
  }
}
```

### 5.4 Disease knowledge base

| Method | Endpoint | Mục đích | Auth |
|---|---|---|---|
| GET | `/diseases` | Danh sách bệnh cây lúa | User |
| GET | `/diseases/{code}` | Chi tiết bệnh, triệu chứng, xử lý | User |
| GET | `/diseases/{code}/articles` | Bài viết liên quan | User |

### 5.5 Community

| Method | Endpoint | Mục đích | Auth |
|---|---|---|---|
| POST | `/posts` | Tạo bài viết kèm ảnh | User |
| GET | `/posts` | Feed bài viết | User |
| GET | `/posts/{postId}` | Chi tiết bài viết | User |
| PUT | `/posts/{postId}` | Sửa bài viết của mình | Owner |
| DELETE | `/posts/{postId}` | Xóa bài viết của mình | Owner/Admin |
| POST | `/posts/{postId}/comments` | Bình luận | User |
| POST | `/posts/{postId}/reactions` | Like/react | User |
| POST | `/posts/{postId}/reports` | Báo cáo spam/nội dung sai | User |

### 5.6 Admin

| Method | Endpoint | Mục đích | Auth |
|---|---|---|---|
| GET | `/admin/dashboard` | Tổng quan hệ thống | Admin |
| GET | `/admin/users` | Danh sách người dùng | Admin |
| PUT | `/admin/users/{userId}/status` | Khóa/mở tài khoản | Admin |
| GET | `/admin/scans` | Danh sách scan toàn hệ thống | Admin |
| GET | `/admin/feedbacks` | Feedback của người dùng | Admin |
| GET | `/admin/posts/reports` | Bài viết bị báo cáo | Admin |
| PUT | `/admin/posts/{postId}/moderation` | Duyệt/ẩn bài viết | Admin |
| POST | `/admin/diseases` | Thêm bệnh | Admin |
| PUT | `/admin/diseases/{code}` | Cập nhật bệnh | Admin |
| POST | `/admin/models` | Đăng ký model version mới | Admin |
| PUT | `/admin/models/{modelId}/activate` | Kích hoạt model | Admin |

### 5.7 AI internal API

Các API này chỉ cho `rice-server` gọi nội bộ, không public cho client.

| Method | Endpoint | Mục đích |
|---|---|---|
| POST | `/internal/ai/predict` | Dự đoán một ảnh |
| POST | `/internal/ai/predict-batch` | Dự đoán nhiều ảnh |
| GET | `/internal/ai/models/active` | Model đang active |
| GET | `/internal/ai/health` | Kiểm tra service AI |

Response AI nên gồm:

```json
{
  "modelVersion": "rice-disease-v1.0.0",
  "latencyMs": 185,
  "predictions": [
    {
      "diseaseCode": "BLAST",
      "confidence": 0.94
    },
    {
      "diseaseCode": "BROWN_SPOT",
      "confidence": 0.04
    }
  ]
}
```

### 5.8 WebSocket event

Endpoint:

```text
/ws/scans
```

Event:

```json
{
  "scanId": "SCAN-20260531-0001",
  "status": "PROCESSING",
  "progress": 70,
  "message": "Đang chạy mô hình dự đoán"
}
```

Trạng thái chuẩn:

- `UPLOADED`
- `QUEUED`
- `PROCESSING`
- `DONE`
- `FAILED`

## 6. Hướng dẫn test thực tế

### 6.1 Test chức năng API

Dùng Postman/Insomnia hoặc REST Client.

Kịch bản tối thiểu:

1. Đăng ký user mới.
2. Đăng nhập lấy access token.
3. Upload ảnh lá lúa hợp lệ.
4. Kiểm tra API trả `scanId`, `prediction`, `confidence`, `modelVersion`.
5. Gọi lịch sử scan và kiểm tra scan mới xuất hiện.
6. Gửi feedback đúng/sai.
7. Đăng nhập admin và kiểm tra feedback xuất hiện trong dashboard.

Tiêu chí đạt:

- API trả HTTP status đúng.
- Response đúng schema.
- Không trả password/token nhạy cảm trong response.
- File ảnh được lưu object storage.
- Scan record được lưu PostgreSQL.

### 6.2 Test tốc độ "nhanh" là như nào

Không nên nói "nhanh" bằng cảm giác. Cần định nghĩa chỉ số:

- Upload ảnh dưới 5 MB: server nhận file dưới 500 ms trong mạng LAN/local.
- Inference AI một ảnh: p95 dưới 1.5 giây với CPU tốt hoặc dưới 500 ms nếu có GPU.
- Tổng thời gian từ upload đến kết quả: p95 dưới 2.5 giây cho ảnh đơn.
- API lịch sử scan: p95 dưới 300 ms khi có cache/pagination.
- WebSocket update trạng thái: event tới client dưới 200 ms sau khi server đổi trạng thái.

Cách test:

- Dùng JMeter, k6 hoặc Gatling tạo 10, 50, 100 user đồng thời upload ảnh mẫu.
- Đo `avg`, `p90`, `p95`, `p99`, error rate.
- Log `latencyMs` riêng cho AI service để biết chậm ở upload, database hay inference.
- Test cùng một bộ ảnh cố định trong `testing/fixtures` để kết quả có thể so sánh giữa các lần chạy.

Ví dụ test hiệu năng cần có:

```text
Scenario A: 10 users, mỗi user upload 5 ảnh, ảnh 1-3 MB.
Kỳ vọng: error rate < 1%, p95 tổng < 2.5 giây.

Scenario B: 50 users đồng thời xem lịch sử scan.
Kỳ vọng: p95 < 300 ms, không full scan database.

Scenario C: AI service bị chậm 5 giây.
Kỳ vọng: server timeout rõ ràng, scan status = FAILED hoặc RETRYING, client không treo.
```

### 6.3 Test độ chính xác AI

Chỉ số nên dùng:

- accuracy;
- precision/recall theo từng bệnh;
- confusion matrix;
- top-1 accuracy;
- top-3 accuracy nếu có nhiều bệnh dễ nhầm.

Kịch bản:

- Tách dataset thành train/validation/test.
- Test set không được trùng ảnh train.
- Mỗi model version phải lưu metric trước khi activate.
- Ảnh người dùng feedback sai được gom vào dataset kiểm định sau khi admin duyệt.

### 6.4 Test bảo mật

Cần test:

- Không có token thì không upload scan.
- User A không xem được scan của User B.
- Admin API từ user thường phải trả `403`.
- Upload file không phải ảnh phải bị từ chối.
- File quá lớn phải bị chặn.
- Rate limit upload scan để chống spam.
- JWT hết hạn phải refresh hoặc yêu cầu login lại.

### 6.5 Test offline/UX desktop

Với JavaFX client:

- Mất mạng khi đang upload: hiển thị lỗi, không crash.
- Server trả lỗi AI timeout: user thấy trạng thái thất bại rõ ràng.
- Click nút quét nhiều lần: client debounce, server idempotency để không tạo nhiều scan trùng.
- Có cache lịch sử gần nhất để xem lại khi mạng yếu.

## 7. Các bảng dữ liệu chính

Nên có các entity/tables:

- `users`
- `roles`
- `refresh_tokens`
- `otp_codes`
- `diseases`
- `disease_recommendations`
- `scans`
- `scan_predictions`
- `scan_feedbacks`
- `posts`
- `post_images`
- `comments`
- `reactions`
- `reports`
- `ai_models`
- `audit_logs`

Trường quan trọng trong `scans`:

- `id`
- `user_id`
- `image_object_key`
- `status`
- `model_version`
- `predicted_disease_code`
- `confidence`
- `latency_ms`
- `created_at`
- `updated_at`

## 8. Prototype nên làm theo thứ tự

Giai đoạn 1:

- Auth cơ bản.
- Upload ảnh.
- Server gọi AI service mock hoặc model thật.
- Lưu lịch sử scan.
- JavaFX hiển thị kết quả.

Giai đoạn 2:

- Knowledge base bệnh.
- Feedback kết quả.
- Admin dashboard cơ bản.
- Rate limit và validation upload.

Giai đoạn 3:

- WebSocket trạng thái scan.
- Model versioning.
- Test hiệu năng.
- Docker Compose.

Giai đoạn 4:

- Community post/comment/report.
- Active learning từ feedback.
- Monitoring log và metric.

## 9. Kết luận kiến trúc

Với bài toán này, kiến trúc hợp lý nhất không phải microservice hoàn chỉnh ngay từ đầu, mà là:

```text
JavaFX Client
  -> Spring Boot Modular Monolith API
    -> PostgreSQL / Redis / MinIO
    -> Python AI Inference Service
  -> Admin Web
```

Cách này đủ giống thực tế doanh nghiệp, đủ sạch để trình bày đồ án, và vẫn có đường nâng cấp khi lượng người dùng hoặc mô hình AI lớn hơn.
