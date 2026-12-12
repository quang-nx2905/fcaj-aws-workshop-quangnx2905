---
title: "Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: "<b>1.3. </b>"
---

# Khám phá máy chủ ảo với Amazon EC2

### Mục tiêu trong tuần

- Nắm bắt tổng quan về Amazon EC2 và cách vận hành máy chủ ảo trên nền tảng AWS.
- Làm quen với các thành phần cốt lõi của EC2 gồm Instance, AMI, Key Pair và Security Group.
- Thực hành quy trình khởi tạo, kết nối và quản trị EC2 Instance.
- Tìm hiểu giải pháp lưu trữ dữ liệu khối với Amazon Elastic Block Store (EBS).

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu khái niệm và mục đích sử dụng của Amazon EC2.<br>- Tìm hiểu các dòng EC2 Instance và tiêu chí lựa chọn cấu hình phù hợp.<br>- Làm quen với Amazon Machine Image (AMI) và Key Pair. | 28/09/2026 | 28/09/2026 | [Amazon EC2 Workshop](https://000004.awsfcaj.com/) |
| 3 | - Nắm quy trình khởi tạo EC2 Instance trên AWS Management Console.<br>- Thực hành lựa chọn AMI, Instance Type và Key Pair.<br>- Tìm hiểu vai trò của Security Group trong việc kiểm soát truy cập mạng tới EC2. | 29/09/2026 | 29/09/2026 | [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)<br>[Amazon EC2 Workshop](https://000004.awsfcaj.com/) |
| 4 | - Tham khảo hướng dẫn truy cập EC2 thông qua giao thức SSH.<br>- Phân biệt Public IP, Private IP và cách dùng Key Pair để xác thực kết nối.<br>- Ôn tập một số câu lệnh Linux cơ bản phục vụ thao tác trên EC2.<br>- Học AWS Systems Manager Session Manager: Kết nối vào EC2 mà không cần mở SSH ra Internet công cộng và xem log phiên cơ bản. | 30/09/2026 | 30/09/2026 | [Connect to EC2 using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)<br>[AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| 5 | - Nghiên cứu các thao tác quản lý vòng đời EC2 Instance:<br>&emsp;+ Start.<br>&emsp;+ Stop.<br>&emsp;+ Reboot.<br>&emsp;+ Terminate.<br>- Phân biệt sự khác nhau giữa trạng thái Stop và Terminate.<br>- Học cách theo dõi tình trạng hoạt động của EC2 Instance.<br>- Học Amazon EC2 Auto Scaling: Tạo cấu hình Auto Scaling đơn giản và tìm hiểu capacity mong muốn, tối thiểu và tối đa. | 01/10/2026 | 01/10/2026 | [EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)<br>[Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |
| 6 | - Khám phá dịch vụ Amazon EBS dùng cho lưu trữ dữ liệu trên EC2.<br>- Theo dõi hướng dẫn tạo mới và gắn EBS Volume vào EC2 Instance.<br>- Tìm hiểu EBS Snapshot và ứng dụng trong sao lưu dữ liệu.<br>- Hệ thống lại toàn bộ kiến thức EC2 đã tiếp thu trong tuần. | 02/10/2026 | 02/10/2026 | [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)<br>[Amazon EC2 Workshop](https://000004.awsfcaj.com/) |

---

### Kết quả đạt được

- Hiểu rõ Amazon EC2 là dịch vụ cung cấp và quản lý máy chủ ảo linh hoạt trên AWS.
- Nắm vững các thành phần cấu thành EC2:
  - **Instance:** Máy chủ ảo vận hành trên hạ tầng AWS.
  - **AMI:** Ảnh mẫu hệ điều hành dùng để khởi tạo EC2 Instance.
  - **Key Pair:** Cặp khóa mã hóa dùng cho việc xác thực khi đăng nhập vào EC2.
  - **Security Group:** Tường lửa ảo giúp kiểm soát lưu lượng mạng vào/ra khỏi EC2.
- Biết quy trình khởi tạo EC2 Instance và lựa chọn cấu hình phù hợp theo tài liệu hướng dẫn.
- Nắm được cách kết nối tới EC2 chạy Linux qua SSH cùng các câu lệnh Linux thông dụng.
- Phân biệt rành mạch tác dụng của các lệnh Start, Stop, Reboot và Terminate.
- Hiểu rõ vai trò của Amazon EBS trong lưu trữ dữ liệu dạng khối và cách dùng EBS Snapshot để sao lưu.
