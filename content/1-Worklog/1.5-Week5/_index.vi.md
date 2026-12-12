---
title: "Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: "<b>1.5. </b>"
---

# Lưu trữ dữ liệu với Amazon S3 và Amazon RDS

### Mục tiêu trong tuần

- Nắm bắt cách thức lưu trữ tệp tin trên AWS bằng Amazon S3.
- Làm quen với các khái niệm cốt lõi của S3 gồm Bucket, Object và Storage Class.
- Tìm hiểu Amazon RDS cùng giải pháp quản trị cơ sở dữ liệu quan hệ trên AWS.
- Thực hành quy trình khởi tạo, vận hành và sao lưu dữ liệu theo tài liệu hướng dẫn.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu tổng quan về Amazon S3 và mục đích ứng dụng.<br>- Tìm hiểu cấu trúc S3 Bucket, Object và cơ chế lưu trữ tệp.<br>- Khảo sát các gói S3 Storage Class thông dụng. | 12/10/2026 | 12/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/)<br>[Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 3 | - Thực hành theo hướng dẫn thao tác trên Amazon S3:<br>&emsp; + Khởi tạo S3 Bucket.<br>&emsp; + Tải lên (Upload) và tải xuống (Download) tệp.<br>&emsp; + Quản lý các Object bên trong Bucket.<br>- Tìm hiểu cơ chế phân quyền truy cập và bảo vệ dữ liệu trên S3.<br>- Học Amazon CloudFront: Đặt CloudFront trước S3 và so sánh việc phân phối qua cache với truy cập trực tiếp. | 13/10/2026 | 13/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/)<br>[Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>[Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 4 | - Nghiên cứu tổng quan về Amazon RDS và vai trò của dịch vụ.<br>- Làm quen với các hệ quản trị cơ sở dữ liệu phổ biến như MySQL và PostgreSQL.<br>- Tìm hiểu DB Instance và cách lựa chọn cấu hình cơ sở dữ liệu phù hợp. | 14/10/2026 | 14/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/)<br>[Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 5 | - Theo dõi hướng dẫn khởi tạo cơ sở dữ liệu trên Amazon RDS.<br>- Tìm hiểu quy trình kết nối RDS với máy chủ EC2.<br>- Nghiên cứu cách dùng Security Group để kiểm soát quyền truy cập vào cơ sở dữ liệu. | 15/10/2026 | 15/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/)<br>[Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 6 | - Học phương pháp sao lưu và phục hồi dữ liệu trên RDS.<br>- Phân biệt tính năng Automated Backup và DB Snapshot.<br>- Đối chiếu đặc điểm lưu trữ giữa Amazon S3 và Amazon RDS.<br>- Ghi chú và tổng kết kiến thức đã tiếp thu trong tuần.<br>- Học Amazon DynamoDB: Tạo một bảng đơn giản, thêm vài item và so sánh lưu trữ key-value với mô hình quan hệ của RDS. | 16/10/2026 | 16/10/2026 | [Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)<br>[AWS Cloud Journey](https://cloudjourney.awsfcaj.com/1-explore/)<br>[Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |

---

### Kết quả đạt được

- Hiểu rõ Amazon S3 là dịch vụ lưu trữ tệp, hình ảnh và dữ liệu phi cấu trúc trên AWS.
- Nắm vững các thành phần cơ bản của Amazon S3:
  - **Bucket:** Không gian lưu trữ dùng để chứa dữ liệu.
  - **Object:** Tệp tin hoặc đơn vị dữ liệu được lưu trong Bucket.
  - **Storage Class:** Các phân tầng lưu trữ tối ưu theo tần suất truy cập và chi phí.
- Thành thạo quy trình tạo Bucket, tải tệp lên và quản lý dữ liệu dựa theo tài liệu hướng dẫn.
- Nắm bắt công dụng của Amazon RDS trong vận hành các hệ cơ sở dữ liệu như MySQL và PostgreSQL.
- Biết cách khởi tạo DB Instance và thiết lập kết nối với EC2 theo hướng dẫn.
- Hiểu rõ hơn về các giải pháp bảo vệ, sao lưu và khôi phục dữ liệu trên RDS.
- Phân biệt rành mạch: Amazon S3 chuyên về lưu trữ tệp, trong khi Amazon RDS phục vụ lưu trữ và quản lý dữ liệu dạng bảng.
