---
title: "Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

# Theo dõi tài nguyên và quản lý chi phí với Amazon CloudWatch và AWS Budgets — Amazon SNS và AWS CloudTrail

### Mục tiêu trong tuần

- Hiểu cách Amazon CloudWatch theo dõi trạng thái và hoạt động của tài nguyên AWS.
- Làm quen với các thành phần CloudWatch Metrics, Logs và Alarms.
- Tìm hiểu AWS Budgets hỗ trợ kiểm soát ngân sách sử dụng AWS như thế nào.
- Khám phá quy trình theo dõi hiệu năng và nhận cảnh báo đúng thời điểm.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét tổng quan và các chức năng giám sát chính của Amazon CloudWatch.<br>- Tìm hiểu cách CloudWatch Metrics thu thập và theo dõi số liệu tài nguyên.<br>- Kiểm tra các chỉ số EC2 như CPU Utilization và Network Traffic. | 19/10/2026 | 19/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 3 | - Tìm hiểu CloudWatch Logs dùng để thu thập và hiển thị nhật ký hoạt động của ứng dụng.<br>- Thực hành dùng CloudWatch Dashboards để trình bày Metrics bằng biểu đồ.<br>- Làm theo hướng dẫn giám sát tài nguyên EC2 bằng CloudWatch. | 20/10/2026 | 20/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 4 | - Tìm hiểu cách CloudWatch Alarms hoạt động và cách thiết lập cảnh báo.<br>- Thực hiện theo hướng dẫn để kích hoạt alarm khi CPU vượt ngưỡng đã chọn.<br>- Xem cách CloudWatch gửi thông báo khi trạng thái alarm thay đổi.<br>- Học Amazon SNS bằng cách tạo topic, subscription và gửi thông báo đơn giản khi CloudWatch alarm chuyển trạng thái. | 21/10/2026 | 21/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| 5 | - Sử dụng AWS Budgets để theo dõi chi phí sử dụng AWS.<br>- So sánh các loại ngân sách như Cost Budget và Usage Budget.<br>- Học cách đặt giới hạn chi tiêu và bật thông báo email. | 22/10/2026 | 22/10/2026 | [AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[AWS Budgets Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 6 | - Thực hành tạo ngân sách AWS bằng cách:<br>&emsp; + Chọn loại ngân sách phù hợp.<br>&emsp; + Nhập mức ngân sách mục tiêu.<br>&emsp; + Thiết lập ngưỡng cảnh báo.<br>&emsp; + Thêm email nhận thông báo.<br>- Tìm hiểu AWS CloudTrail qua việc xem hoạt động gần đây của account và xác định user hoặc service thực hiện API action được ghi nhận. | 23/10/2026 | 23/10/2026 | [AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[Creating a Budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)<br>[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |

---

### Kết quả đạt được

- Hiểu Amazon CloudWatch giúp quan sát tình trạng vận hành của tài nguyên và ứng dụng AWS.
- Làm quen với bốn chức năng trọng tâm của CloudWatch:
  - **Metrics:** Ghi nhận các số đo hiệu năng như CPU utilization và network traffic.
  - **Logs:** Tập hợp và kiểm tra log của hệ thống, ứng dụng.
  - **Alarms:** Đánh giá Metrics và gửi cảnh báo khi vượt ngưỡng cấu hình.
  - **Dashboards:** Trình bày dữ liệu giám sát bằng biểu đồ trực quan.
- Biết cách xem các chỉ số hiệu năng EC2 thông qua hướng dẫn CloudWatch.
- Nhận ra CloudWatch Alarms hỗ trợ phát hiện các tình trạng bất thường cần xử lý.
- Hiểu AWS Budgets dùng để theo dõi chi phí cloud và mức tiêu thụ tài nguyên.
- Thực hành được việc tạo budget, đặt ngưỡng cảnh báo và cấu hình email thông báo.
- Hiểu rõ AWS Budgets chỉ gửi cảnh báo chi tiêu, không tự động chặn khoản phí khi vượt ngân sách.
