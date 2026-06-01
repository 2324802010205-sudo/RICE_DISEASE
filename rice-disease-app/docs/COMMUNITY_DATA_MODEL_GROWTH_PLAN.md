# Kế hoạch phát triển model từ ảnh cộng đồng

## Mục tiêu

Model không chỉ học từ dataset ban đầu, mà còn cải thiện dần từ:

- ảnh người dùng quét;
- feedback đúng/sai;
- ảnh đăng trong cộng đồng;
- dữ liệu được admin/chuyên gia kiểm duyệt.

Nguyên tắc quan trọng: **không đưa ảnh người dùng vào training tự động ngay lập tức**. Cần kiểm duyệt, làm sạch, gắn nhãn và theo dõi chất lượng.

## Luồng dữ liệu đề xuất

```text
User scan image
  -> Backend lưu ảnh + kết quả predict + metadata
  -> User gửi feedback đúng/sai
  -> Admin/chuyên gia duyệt dữ liệu
  -> Gán nhãn chuẩn
  -> Đưa vào curated dataset
  -> Train/evaluate model mới
  -> So sánh metric
  -> Kích hoạt model version mới nếu đạt
```

## Dữ liệu cần lưu khi người dùng quét

Mỗi lần scan nên lưu:

- user id;
- scan id;
- ảnh gốc trong object storage;
- ảnh đã preprocess nếu cần;
- thời gian scan;
- vị trí tương đối nếu người dùng cho phép;
- giống lúa nếu có;
- giai đoạn cây nếu có;
- kết quả model dự đoán;
- confidence;
- model version;
- latency;
- feedback của người dùng;
- trạng thái kiểm duyệt dữ liệu.

## Trạng thái dữ liệu cho model

Nên có pipeline trạng thái:

```text
RAW
  -> USER_FEEDBACK_RECEIVED
  -> ADMIN_REVIEWING
  -> APPROVED_FOR_DATASET
  -> REJECTED
  -> LABELED
  -> TRAINING_READY
  -> USED_IN_MODEL_VERSION
```

Ý nghĩa:

- `RAW`: ảnh mới được upload, chưa đủ tin cậy để training.
- `USER_FEEDBACK_RECEIVED`: người dùng xác nhận đúng/sai hoặc chọn bệnh đúng.
- `ADMIN_REVIEWING`: admin/chuyên gia đang kiểm tra.
- `APPROVED_FOR_DATASET`: ảnh đạt chất lượng.
- `REJECTED`: ảnh mờ, sai đối tượng, trùng lặp hoặc không có quyền sử dụng.
- `LABELED`: đã có nhãn chuẩn.
- `TRAINING_READY`: sẵn sàng đưa vào lần train tiếp theo.
- `USED_IN_MODEL_VERSION`: đã được dùng trong version model cụ thể.

## Chống dữ liệu bẩn

Không phải ảnh cộng đồng nào cũng tốt. Cần lọc:

- ảnh mờ;
- ảnh không phải cây lúa;
- ảnh trùng;
- ảnh bị chỉnh sửa quá nhiều;
- ảnh thiếu vùng lá bệnh;
- feedback mâu thuẫn;
- user spam;
- nhãn không chắc chắn.

Có thể dùng nhiều lớp kiểm soát:

- validate file khi upload;
- image quality check;
- duplicate detection bằng perceptual hash;
- admin review;
- expert review với mẫu quan trọng;
- chỉ đưa ảnh có nhãn tin cậy vào training.

## Active learning

Nên ưu tiên đưa vào kiểm duyệt các ảnh mà model không chắc:

- confidence thấp;
- top-2 prediction gần nhau;
- bệnh hiếm;
- vùng địa lý mới;
- feedback người dùng báo model sai;
- ảnh được nhiều người tương tác trong cộng đồng.

Cách này giúp dataset tăng chất lượng thay vì chỉ tăng số lượng.

## Quản lý version model

Mỗi model version cần lưu:

- model id;
- version;
- ngày train;
- dataset version;
- số lượng ảnh train/validation/test;
- metric tổng;
- metric theo từng bệnh;
- confusion matrix;
- trạng thái: candidate, active, archived;
- người phê duyệt.

Không activate model mới chỉ vì accuracy tổng cao hơn. Cần kiểm tra recall của từng bệnh quan trọng, đặc biệt bệnh gây thiệt hại lớn.

## Quy trình release model mới

1. Gom ảnh đã duyệt vào dataset version mới.
2. Train model candidate.
3. Evaluate trên test set cố định.
4. So sánh với model active.
5. Kiểm tra lỗi theo từng bệnh.
6. Admin/chuyên gia duyệt.
7. Deploy canary nếu có nhiều người dùng.
8. Theo dõi feedback sau release.
9. Rollback nếu model mới gây lỗi nghiêm trọng.

## Privacy và consent

Cần có cơ chế đồng ý sử dụng ảnh:

- người dùng biết ảnh có thể được dùng để cải thiện model;
- có tùy chọn không chia sẻ cho training nếu yêu cầu;
- xóa hoặc ẩn thông tin cá nhân;
- không lưu GPS chính xác nếu không cần;
- có chính sách retention dữ liệu.

## Kết luận

Hướng phát triển tốt nhất là biến hệ thống thành vòng lặp học dữ liệu:

```text
Predict -> Feedback -> Review -> Curated Dataset -> Train -> Evaluate -> Deploy -> Monitor
```

Đây là cách doanh nghiệp xử lý AI thực tế: model không đứng yên, nhưng dữ liệu mới phải được kiểm soát chất lượng trước khi đưa vào training.

