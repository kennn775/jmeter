# Báo Cáo Kiểm Thử Hiệu Năng Với JMeter

## 1. Giới thiệu

Báo cáo này trình bày kết quả kiểm thử hiệu năng sử dụng công cụ Apache JMeter.

Website được kiểm thử:

https://www.wikipedia.org

Mục tiêu của bài kiểm thử là đánh giá khả năng hoạt động của website khi có nhiều người dùng truy cập cùng lúc.

---

# 2. Môi trường kiểm thử

Công cụ sử dụng:

- Apache JMeter 5.6.3

Các trang được kiểm thử:

- /
- /wiki/Software
- /wiki/Computer
- /wiki/Internet

---

# 3. Các kịch bản kiểm thử

Ba kịch bản kiểm thử khác nhau được tạo bằng Thread Group với các tham số khác nhau.

---

# Kịch bản 1 – Tải nhẹ (Basic Load)

Cấu hình:

| Tham số | Giá trị |
|---|---|
| Số người dùng | 10 |
| Ramp-up | 1 giây |
| Loop Count | 5 |

Kết quả:

| Chỉ số | Giá trị |
|---|---|
| Samples | 50 |
| Thời gian phản hồi trung bình | 378 ms |
| Thời gian nhỏ nhất | 73 ms |
| Thời gian lớn nhất | 1375 ms |
| Tỷ lệ lỗi | 0% |
| Throughput | 16.1 request/giây |

Ảnh kết quả:

![Basic Test](screenshots/basic.png)

---

# Kịch bản 2 – Tải trung bình (Medium Load)

Cấu hình:

| Tham số | Giá trị |
|---|---|
| Số người dùng | 50 |
| Ramp-up | 30 giây |
| Loop Count | 5 |

Kết quả:

| Chỉ số | Giá trị |
|---|---|
| Tổng Samples | 500 |
| Thời gian phản hồi trung bình | 703 ms |
| Tỷ lệ lỗi | 0% |
| Throughput | 9.7 request/giây |

Ảnh kết quả:

![Medium Test](screenshots/medium.png)

---

# Kịch bản 3 – Kịch bản tùy chỉnh (Custom Scenario)

Cấu hình:

| Tham số | Giá trị |
|---|---|
| Số người dùng | 20 |
| Ramp-up | 5 giây |
| Thời gian chạy | 60 giây |

Kết quả:

| Chỉ số | Giá trị |
|---|---|
| Tổng Samples | 2400 |
| Thời gian phản hồi trung bình | 902 ms |
| Tỷ lệ lỗi | 0% |
| Throughput | 18.4 request/giây |

Ảnh kết quả:

![Custom Test](screenshots/heavy.png)

---

# 4. Kết luận

Các bài kiểm thử cho thấy website có thể xử lý nhiều người dùng truy cập cùng lúc mà không xảy ra lỗi.

Một số nhận xét chính:

- Tỷ lệ lỗi luôn ở mức **0%** trong tất cả các kịch bản.
- Thời gian phản hồi trung bình tăng khi số lượng người dùng tăng.
- Throughput vẫn duy trì ổn định khi tải tăng.

Điều này cho thấy máy chủ có khả năng xử lý mức tải trung bình khá tốt.

---

# 5. Các file trong thư mục

Thư mục này bao gồm:

- File kế hoạch kiểm thử JMeter (`test_plan.jmx`)
- Ảnh kết quả kiểm thử
- File kết quả dạng CSV
- Báo cáo kiểm thử hiệu năng