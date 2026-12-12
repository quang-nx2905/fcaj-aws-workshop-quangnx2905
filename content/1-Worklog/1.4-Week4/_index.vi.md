---
title: "Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---

# Thiết lập mạng đám mây với Amazon VPC

### Mục tiêu trong tuần

- Hiểu rõ vai trò của Amazon VPC trong việc thiết lập và quản lý hạ tầng mạng trên AWS.
- Làm quen với các thành phần mạng cốt lõi như Subnet, Route Table và Internet Gateway.
- Nắm cách vận dụng Security Group và Network ACL để kiểm soát an ninh mạng cho tài nguyên.
- Thực hành quy trình dựng VPC và kết nối máy chủ EC2 trong mạng nội bộ AWS.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu tổng quan về Amazon VPC và mục đích ứng dụng.<br>- Tìm hiểu ký hiệu CIDR và phương pháp quy hoạch dải IP trong VPC.<br>- Phân biệt đặc điểm giữa Public Subnet và Private Subnet. | 05/10/2026 | 05/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| 3 | - Tìm hiểu cơ chế định tuyến lưu lượng thông qua Route Table.<br>- Khảo sát chức năng của Internet Gateway và NAT Gateway.<br>- Nắm cách các tài nguyên bên trong VPC giao tiếp ra mạng Internet. | 06/10/2026 | 06/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 4 | - Nghiên cứu hai lớp bảo vệ mạng gồm Security Group và Network ACL.<br>- Học cách thiết lập các quy tắc Inbound Rules và Outbound Rules.<br>- Đối chiếu cơ chế kiểm soát lưu lượng giữa Security Group và Network ACL. | 07/10/2026 | 07/10/2026 | [AWS VPC Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)<br>[Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 5 | - Thực hành theo bài hướng dẫn cấu hình AWS VPC:<br>&emsp; + Khởi tạo VPC.<br>&emsp; + Thiết lập Public Subnet và Private Subnet.<br>&emsp; + Tạo và gắn Internet Gateway.<br>&emsp; + Cập nhật bảng định tuyến Route Table.<br>&emsp; + Cấu hình Security Group.<br>- Học Elastic Load Balancing: Tìm hiểu Application Load Balancer phân phối request HTTP đến các target khỏe trong VPC. | 08/10/2026 | 08/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 6 | - Tìm hiểu cách triển khai EC2 Instance bên trong VPC vừa tạo.<br>- Tham khảo bước kiểm tra khả năng kết nối tới EC2.<br>- Thực hành dọn dẹp và xóa tài nguyên sau bài lab để tránh phát sinh chi phí.<br>- Hệ thống hóa toàn bộ kiến thức VPC đã học trong tuần.<br>- Học VPC Flow Logs: Bật flow log cơ bản và xem traffic được chấp nhận hoặc từ chối để hỗ trợ xử lý sự cố. | 09/10/2026 | 09/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |

---

### Kết quả đạt được

- Hiểu rõ Amazon VPC dùng để kiến tạo và vận hành mạng riêng biệt trên hạ tầng AWS.
- Nắm vững các thành phần cấu trúc cơ bản của VPC:
  - **Subnet:** Phân chia không gian mạng VPC thành các phân đoạn nhỏ hơn.
  - **Route Table:** Quy định lộ trình điều hướng của các gói tin mạng.
  - **Internet Gateway:** Cầu nối cho phép tài nguyên trong VPC trao đổi lưu lượng với Internet khi được cấu hình đúng.
  - **NAT Gateway:** Cho phép tài nguyên thuộc Private Subnet chủ động kết nối ra Internet mà vẫn chặn các kết nối trực tiếp từ bên ngoài vào.
- Phân biệt rõ ràng mục đích sử dụng giữa Public Subnet và Private Subnet.
- Hiểu cách Security Group và Network ACL phối hợp kiểm soát lưu lượng mạng.
- Thành thạo các bước khởi tạo VPC, Subnet, Internet Gateway và Route Table theo tài liệu hướng dẫn.
- Nắm được cơ chế giao tiếp giữa EC2 và các thành phần khác trong cùng VPC.
