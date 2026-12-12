---
title: "Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: "<b>1.5. </b>"
---

# Quản lý dữ liệu bằng Amazon S3 và Amazon RDS — Amazon CloudFront và Amazon DynamoDB

### Mục tiêu trong tuần

- Hiểu cách Amazon S3 cung cấp khả năng lưu trữ tệp và object trên AWS.
- Nắm các khái niệm nền tảng của S3 gồm Bucket, Object và Storage Class.
- Khám phá Amazon RDS và phương thức vận hành cơ sở dữ liệu quan hệ được quản lý trên AWS.
- Thực hiện các bài hướng dẫn về tạo, quản lý và sao lưu dữ liệu trong các dịch vụ lưu trữ AWS.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét tổng quan về Amazon S3 và các trường hợp sử dụng chính.<br>- Tìm hiểu Bucket, Object và cách sắp xếp tệp trong S3.<br>- Khảo sát những Storage Class thường dùng của S3. | 12/10/2026 | 12/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/)<br>[Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 3 | - Thực hiện các bài thực hành Amazon S3 về:<br>&emsp; + Tạo S3 Bucket.<br>&emsp; + Upload và Download tệp.<br>&emsp; + Quản lý Object trong Bucket.<br>- Xem xét policy truy cập và các cơ chế bảo vệ dữ liệu của S3.<br>- Khám phá Amazon CloudFront bằng cách đặt CloudFront trước S3 rồi so sánh phân phối qua cache với truy cập trực tiếp. | 13/10/2026 | 13/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/)<br>[Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>[Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 4 | - Tìm hiểu mục đích và các tính năng cơ sở dữ liệu được quản lý của Amazon RDS.<br>- Làm quen với các engine quan hệ như MySQL và PostgreSQL.<br>- Nghiên cứu DB Instance và tiêu chí lựa chọn thông số phù hợp. | 14/10/2026 | 14/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/)<br>[Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 5 | - Thực hành tạo cơ sở dữ liệu quan hệ bằng Amazon RDS theo tài liệu hướng dẫn.<br>- Học cách kết nối cơ sở dữ liệu RDS với EC2 Instance.<br>- Tìm hiểu Security Group kiểm soát traffic tới database như thế nào. | 15/10/2026 | 15/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/)<br>[Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 6 | - Ôn lại quy trình backup và restore trong Amazon RDS.<br>- So sánh Automated Backup với DB Snapshot.<br>- Đối chiếu mô hình lưu trữ dữ liệu của Amazon S3 và Amazon RDS.<br>- Ghi lại và tổng kết các nội dung chính trong tuần.<br>- Tìm hiểu Amazon DynamoDB bằng cách tạo bảng đơn giản, thêm một vài item và so sánh lưu trữ key-value với mô hình quan hệ của RDS. | 16/10/2026 | 16/10/2026 | [Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)<br>[AWS Cloud Journey](https://cloudjourney.awsfcaj.com/1-explore/)<br>[Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |

---

### Kết quả đạt được

- Hiểu Amazon S3 lưu trữ tệp, hình ảnh và dữ liệu phi cấu trúc dưới dạng object trên AWS.
- Nắm các thành phần chính của Amazon S3:
  - **Bucket:** Vùng chứa logic dành cho các Object trong Amazon S3.
  - **Object:** Một tệp hoặc đơn vị dữ liệu nằm trong S3 Bucket.
  - **Storage Class:** Tầng lưu trữ được chọn theo tần suất truy cập và mục tiêu chi phí.
- Biết cách tạo Bucket, upload Object và quản lý dữ liệu theo hướng dẫn AWS.
- Hiểu Amazon RDS cung cấp môi trường cơ sở dữ liệu quan hệ được quản lý cho MySQL và PostgreSQL.
- Biết cách tạo DB Instance và kết nối an toàn với EC2 Instance.
- Củng cố kiến thức về bảo vệ, sao lưu và khôi phục dữ liệu trên RDS.
- Phân biệt rõ Amazon S3 dành cho object storage, còn Amazon RDS dành cho dữ liệu quan hệ có cấu trúc.
