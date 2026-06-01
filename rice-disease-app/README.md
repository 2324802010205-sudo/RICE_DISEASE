# Rice Disease Detection App

Dự án prototype phát hiện bệnh cây lúa từ hình ảnh, dùng JavaFX cho ứng dụng desktop, Spring Boot cho API nghiệp vụ, Python AI service cho mô hình nhận diện ảnh, và admin web cho quản trị dữ liệu.

## Mục tiêu

- Người dùng upload hoặc chụp ảnh lá lúa để phát hiện bệnh.
- Hệ thống trả về tên bệnh, độ tin cậy, mức độ nghiêm trọng và khuyến nghị xử lý.
- Lưu lịch sử quét để người dùng xem lại.
- Thu thập feedback từ người dùng để cải thiện model theo thời gian.
- Admin quản lý người dùng, dữ liệu bệnh, bài viết cộng đồng, feedback và phiên bản model.

## Kiến trúc chọn dùng

Kiến trúc đề xuất là **Layered Clean Architecture + MVC + Modular Monolith**.

```text
JavaFX Client
  -> Spring Boot Modular Monolith API
    -> PostgreSQL / Redis / MinIO
    -> Python AI Inference Service
  -> Admin Web
```

Lý do chọn kiến trúc này:

- Phù hợp với prototype doanh nghiệp: đủ rõ ràng, dễ triển khai, dễ test, chưa bị phức tạp như microservice đầy đủ.
- Java server giữ nghiệp vụ trung tâm: bảo mật, phân quyền, lưu lịch sử, kiểm duyệt, thống kê.
- Python AI service tách riêng vì xử lý ảnh, PyTorch/TensorFlow và pipeline model phù hợp với Python hơn Java.
- Có thể mở rộng sau: khi tải lớn, tách AI, community, notification hoặc admin thành service riêng.

## Tài liệu chính

- [Architecture, API, Test Plan](docs/RICE_DISEASE_ARCHITECTURE_API_TEST_PLAN.md)
- [Project Structure](docs/PROJECT_STRUCTURE.md)
- [Enterprise Architecture Decision](docs/ENTERPRISE_ARCHITECTURE_DECISION.md)
- [Community Data & Model Growth Plan](docs/COMMUNITY_DATA_MODEL_GROWTH_PLAN.md)
- [File Responsibilities](docs/FILES_AND_RESPONSIBILITIES.md)

## Kế hoạch 2 tháng

File Excel phân task chi tiết:

- `docs/RICE_DISEASE_2_MONTH_TASK_PLAN.xlsx`

