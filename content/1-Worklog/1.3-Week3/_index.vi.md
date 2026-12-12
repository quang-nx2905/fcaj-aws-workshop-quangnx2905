---
title: "Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: "<b>1.3. </b>"
---

# Làm việc với máy chủ ảo bằng Amazon EC2 — Systems Manager Session Manager và EC2 Auto Scaling

### Mục tiêu trong tuần

- Hình dung tổng quan về Amazon EC2 và cách máy chủ ảo hoạt động trên AWS.
- Tìm hiểu các thành phần chính của EC2 gồm Instance, AMI, Key Pair và Security Group.
- Thực hành các bước khởi tạo, kết nối và quản lý EC2 Instance.
- Khám phá hình thức lưu trữ dạng khối thông qua Amazon Elastic Block Store (EBS).

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét khái niệm và mục đích của Amazon EC2.<br>- Khảo sát các loại EC2 Instance và cách chọn cấu hình thích hợp.<br>- Làm quen với Amazon Machine Image (AMI) cùng Key Pair. | 28/09/2026 | 28/09/2026 | [Amazon EC2 Workshop](https://000004.awsfcaj.com/) |
| 3 | - Thực hiện theo quy trình tạo EC2 Instance trên AWS Management Console.<br>- Luyện tập chọn AMI, Instance Type và Key Pair.<br>- Tìm hiểu cách Security Group điều tiết quyền truy cập mạng vào EC2. | 29/09/2026 | 29/09/2026 | [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)<br>[Amazon EC2 Workshop](https://000004.awsfcaj.com/) |
| 4 | - Thực hành kết nối tới EC2 bằng SSH theo tài liệu hướng dẫn.<br>- Đối chiếu Public IP với Private IP và tìm hiểu xác thực bằng Key Pair.<br>- Luyện các lệnh Linux cần thiết khi thao tác trên EC2.<br>- Tìm hiểu AWS Systems Manager Session Manager bằng cách kết nối EC2 mà không công khai SSH ra Internet và xem các session log cơ bản. | 30/09/2026 | 30/09/2026 | [Connect to EC2 using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)<br>[AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| 5 | - Xem xét các thao tác trong vòng đời EC2 Instance:<br>&emsp;+ Start.<br>&emsp;+ Stop.<br>&emsp;+ Reboot.<br>&emsp;+ Terminate.<br>- Làm rõ điểm khác nhau giữa Stop và Terminate.<br>- Học cách quan sát trạng thái của EC2 Instance.<br>- Khám phá Amazon EC2 Auto Scaling bằng cách tạo cấu hình đơn giản và xem capacity mong muốn, tối thiểu, tối đa. | 01/10/2026 | 01/10/2026 | [EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)<br>[Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |
| 6 | - Tìm hiểu cách Amazon EBS cung cấp lưu trữ cho EC2 Instance.<br>- Thực hành tạo EBS Volume và gắn vào EC2 Instance.<br>- Nghiên cứu EBS Snapshot và vai trò trong việc sao lưu dữ liệu.<br>- Ôn lại toàn bộ chủ đề EC2 đã học trong tuần. | 02/10/2026 | 02/10/2026 | [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)<br>[Amazon EC2 Workshop](https://000004.awsfcaj.com/) |

---

### Kết quả đạt được

- Hiểu Amazon EC2 là dịch vụ giúp tạo và quản lý máy chủ ảo có khả năng mở rộng trên AWS.
- Làm quen với các khối thành phần quan trọng của EC2:
  - **Instance:** Máy chủ ảo được chạy trên hạ tầng AWS.
  - **AMI:** Mẫu image đã chuẩn bị để khởi tạo EC2 Instance.
  - **Key Pair:** Cặp khóa mã hóa dùng để xác thực kết nối tới EC2.
  - **Security Group:** Firewall ảo kiểm soát traffic vào và ra của EC2.
- Biết cách tạo EC2 Instance và lựa chọn thông số phù hợp qua bài thực hành AWS.
- Thực hiện được kết nối SSH tới EC2 Linux và sử dụng các lệnh Linux cơ bản.
- Phân biệt rõ ý nghĩa của Start, Stop, Reboot và Terminate.
- Hiểu Amazon EBS cung cấp block storage bền vững cho EC2 và EBS Snapshot hỗ trợ sao lưu dữ liệu.
