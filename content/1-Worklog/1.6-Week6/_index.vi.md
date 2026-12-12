---
title: "Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

# Giám sát tài nguyên và kiểm soát chi phí bằng Amazon CloudWatch và AWS Budgets

### Mục tiêu trong tuần

- Nắm bắt vai trò của Amazon CloudWatch trong việc theo dõi trạng thái tài nguyên trên AWS.
- Thực hành làm quen với các thành phần CloudWatch Metrics, Logs và Alarms.
- Hiểu cách thức vận hành của AWS Budgets để quản lý ngân sách sử dụng AWS.
- Tiếp cận quy trình giám sát hiệu năng hệ thống và thiết lập cảnh báo kịp thời.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu tổng quan về Amazon CloudWatch và mục đích sử dụng.<br>- Tìm hiểu cơ chế thu thập chỉ số qua CloudWatch Metrics.<br>- Khảo sát các thông số của EC2 như CPU Utilization và Network Traffic. | 19/10/2026 | 19/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 3 | - Tìm hiểu CloudWatch Logs để tra cứu nhật ký hoạt động của ứng dụng.<br>- Làm quen với CloudWatch Dashboards nhằm trực quan hóa các chỉ số bằng biểu đồ.<br>- Tham khảo bài hướng dẫn giám sát tài nguyên EC2 thông qua CloudWatch. | 20/10/2026 | 20/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 4 | - Nghiên cứu cơ chế hoạt động và cách cấu hình CloudWatch Alarms.<br>- Theo dõi hướng dẫn thiết lập cảnh báo khi mức sử dụng CPU vượt ngưỡng cho phép.<br>- Tìm hiểu cách CloudWatch phát thông báo tự động khi cảnh báo được kích hoạt.<br>- Học Amazon SNS: Tạo topic và subscription, sau đó gửi thông báo khi trạng thái CloudWatch alarm thay đổi. | 21/10/2026 | 21/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| 5 | - Khám phá AWS Budgets để theo dõi chi tiêu trên nền tảng AWS.<br>- Phân biệt các loại ngân sách phổ biến như Cost Budget và Usage Budget.<br>- Tìm hiểu cách thiết lập hạn mức ngân sách và cấu hình nhận cảnh báo qua email. | 22/10/2026 | 22/10/2026 | [AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[AWS Budgets Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 6 | - Thực hành theo quy trình khởi tạo ngân sách trên AWS Budgets:<br>&emsp; + Lựa chọn loại ngân sách phù hợp.<br>&emsp; + Khai báo mức chi phí dự kiến.<br>&emsp; + Cài đặt ngưỡng cảnh báo.<br>&emsp; + Thêm địa chỉ email nhận thông báo.<br>- Học AWS CloudTrail: Xem các hoạt động gần đây của account và xác định user hoặc service đã thực hiện API action. | 23/10/2026 | 23/10/2026 | [AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[Creating a Budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)<br>[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |

---

### Kết quả đạt được

- Nắm được chức năng của Amazon CloudWatch trong việc theo dõi tình trạng vận hành của tài nguyên và ứng dụng AWS.
- Làm quen với bốn tính năng trọng tâm của CloudWatch:
  - **Metrics:** Giám sát các chỉ số hiệu năng như mức CPU và lưu lượng mạng.
  - **Logs:** Thu thập và kiểm tra nhật ký hoạt động của hệ thống.
  - **Alarms:** Thiết lập cảnh báo khi thông số vượt quá ngưỡng định sẵn.
  - **Dashboards:** Hiển thị trực quan các chỉ số giám sát dưới dạng biểu đồ.
- Biết cách theo dõi thông số vận hành của EC2 trên CloudWatch dựa theo tài liệu hướng dẫn.
- Hiểu rõ vai trò của CloudWatch Alarms trong việc phát hiện sớm các biến động bất thường.
- Nắm bắt công dụng của AWS Budgets trong theo dõi chi phí và mức độ tiêu thụ tài nguyên.
- Thành thạo quy trình tạo ngân sách, đặt ngưỡng cảnh báo và thiết lập email thông báo.
- Nhận thức rõ giới hạn của AWS Budgets: hỗ trợ gửi cảnh báo chi phí nhưng không tự động chặn mọi khoản phát sinh vượt hạn mức.
