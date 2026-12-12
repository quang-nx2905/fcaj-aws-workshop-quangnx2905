---
title: "Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---

# Thiết kế mạng đám mây bằng Amazon VPC — Elastic Load Balancing và VPC Flow Logs

### Mục tiêu trong tuần

- Hiểu cách Amazon VPC tạo ra và quản lý mạng ảo tách biệt trên AWS.
- Tìm hiểu các thành phần mạng chủ yếu như Subnet, Route Table và Internet Gateway.
- Khám phá cách Security Group và Network ACL phối hợp bảo vệ tài nguyên AWS.
- Thực hành xây dựng VPC và kết nối EC2 Instance trong môi trường mạng AWS.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét tổng quan và mục đích chính của Amazon VPC.<br>- Tìm hiểu ký hiệu CIDR và cách chia dải địa chỉ IP trong VPC.<br>- So sánh Public Subnet với Private Subnet. | 05/10/2026 | 05/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| 3 | - Khám phá Route Table và cách xác định hướng đi của traffic.<br>- Tìm hiểu chức năng của Internet Gateway và NAT Gateway.<br>- Nắm cách tài nguyên trong VPC kết nối với Internet. | 06/10/2026 | 06/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 4 | - Tìm hiểu Security Group và Network Access Control List (Network ACL).<br>- Thực hành cấu hình Inbound Rules và Outbound Rules.<br>- So sánh cách Security Group và Network ACL lọc lưu lượng mạng. | 07/10/2026 | 07/10/2026 | [AWS VPC Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)<br>[Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 5 | - Thực hiện các bài thực hành AWS VPC về:<br>&emsp; + Tạo VPC.<br>&emsp; + Thiết lập Public Subnet và Private Subnet.<br>&emsp; + Gắn Internet Gateway.<br>&emsp; + Cập nhật Route Table.<br>&emsp; + Cấu hình Security Group.<br>- Tìm hiểu Elastic Load Balancing và cách Application Load Balancer phân phối HTTP request tới các target khỏe trong VPC. | 08/10/2026 | 08/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 6 | - Thực hành triển khai EC2 Instance trong VPC tùy chỉnh.<br>- Làm theo các bước kiểm tra kết nối mạng tới EC2.<br>- Dọn dẹp tài nguyên lab sau khi hoàn thành để hạn chế chi phí không cần thiết.<br>- Ôn lại các khái niệm VPC đã học trong tuần.<br>- Tìm hiểu VPC Flow Logs bằng cách bật flow log cơ bản và kiểm tra traffic được chấp nhận hoặc từ chối để xử lý sự cố. | 09/10/2026 | 09/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |

---

### Kết quả đạt được

- Hiểu Amazon VPC được dùng để tạo và vận hành mạng ảo tách biệt trên AWS.
- Nắm các thành phần cấu trúc quan trọng của VPC:
  - **Subnet:** Chia dải mạng của VPC thành các mạng con nhỏ hơn, dễ quản lý.
  - **Route Table:** Chứa các quy tắc xác định hướng đi của traffic.
  - **Internet Gateway:** Cho phép tài nguyên VPC trao đổi traffic với Internet khi cấu hình phù hợp.
  - **NAT Gateway:** Giúp tài nguyên trong Private Subnet chủ động truy cập Internet mà không mở kết nối trực tiếp từ bên ngoài vào.
- Phân biệt được mục đích của Public Subnet và Private Subnet.
- Hiểu cách Security Group và Network ACL thực thi việc kiểm soát truy cập mạng.
- Biết quy trình tạo VPC, Subnet, Internet Gateway và Route Table theo hướng dẫn AWS.
- Hiểu cách EC2 Instance giao tiếp với các tài nguyên khác trong cùng VPC.
