# File và trách nhiệm cần có

Tài liệu này liệt kê các file/tài liệu cần thiết nhất cho prototype doanh nghiệp. Hiện tại chỉ tạo tài liệu, chưa viết code triển khai.

## Root

| File | Mục đích |
|---|---|
| `README.md` | Giới thiệu dự án, kiến trúc tổng quan, tài liệu chính |
| `pom.xml` | Sau này dùng làm Maven parent quản lý các module Java |
| `.env.example` | Sau này mô tả biến môi trường cần có |
| `docker-compose.yml` | Sau này chạy PostgreSQL, Redis, MinIO, server, AI service local |

## docs

| File | Mục đích |
|---|---|
| `RICE_DISEASE_ARCHITECTURE_API_TEST_PLAN.md` | Kiến trúc, API, test plan tổng hợp |
| `PROJECT_STRUCTURE.md` | Giải thích cấu trúc thư mục |
| `ENTERPRISE_ARCHITECTURE_DECISION.md` | Giải thích tại sao chọn kiến trúc hiện tại |
| `COMMUNITY_DATA_MODEL_GROWTH_PLAN.md` | Kế hoạch dùng ảnh cộng đồng để cải thiện model |
| `FILES_AND_RESPONSIBILITIES.md` | Giải thích file nào dùng để làm gì |
| `RICE_DISEASE_2_MONTH_TASK_PLAN.xlsx` | Excel phân task chi tiết trong 2 tháng |

## rice-client

| Nhóm file sau này | Mục đích |
|---|---|
| `app` | Khởi động JavaFX app, cấu hình scene |
| `controller` | Điều khiển màn hình FXML |
| `service` | Logic phía client như auth, scan, cache |
| `http` | API client gọi Spring Boot backend |
| `model` | Model hiển thị phía client |
| `util` | Helper nhỏ, format, validation |
| `resources/fxml` | Giao diện FXML |
| `resources/css` | Style JavaFX |
| `resources/images` | Icon, ảnh minh họa |

## rice-server

| Nhóm file sau này | Mục đích |
|---|---|
| `config` | Cấu hình Spring, security, CORS, storage, Redis |
| `controller` | REST API endpoint |
| `application` | Use case/service nghiệp vụ |
| `domain` | Entity/domain model |
| `repository` | Truy cập PostgreSQL |
| `infrastructure` | Adapter gọi AI, MinIO, Email, Redis |
| `security` | JWT, role, permission |
| `dto` | Request/response DTO |
| `exception` | Exception handler chuẩn |
| `resources/db/migration` | Migration database bằng Flyway |

## rice-ai

| Nhóm file sau này | Mục đích |
|---|---|
| `app` | Khởi tạo AI service |
| `route` | Internal predict API |
| `service` | Preprocess, inference, batch predict |
| `model` | Model file, model loader, metadata |
| `dataset` | Dataset version, cấu trúc dữ liệu train/evaluate |

## rice-admin-web

| Nhóm file sau này | Mục đích |
|---|---|
| `pages` | Trang admin |
| `components` | Component dùng lại |
| `services` | Hàm gọi backend API |

## testing

| Nhóm file sau này | Mục đích |
|---|---|
| `api` | Postman collection hoặc REST request mẫu |
| `performance` | Kịch bản k6/JMeter/Gatling |
| `fixtures` | Ảnh mẫu và dữ liệu test |

