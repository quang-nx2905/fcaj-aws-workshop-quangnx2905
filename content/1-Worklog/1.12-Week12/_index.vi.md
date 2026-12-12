---
title: "Tuần 12"
date: 2026-11-29
weight: 12
chapter: false
pre: "<b>1.12. </b>"
---

# Củng cố kiến thức, rà soát hệ thống Tindy và hoàn tất báo cáo thực tập — Amazon Route 53 và AWS Secrets Manager

### Mục tiêu trong tuần

- Sắp xếp lại toàn bộ kiến thức AWS đã tích lũy trong thời gian thực tập.
- Rà soát ứng dụng Tindy và các thành phần AWS liên quan theo quy trình end-to-end.
- Tổ chức, chỉnh sửa nội dung Worklog và các tài liệu tham khảo.
- Học cách xây dựng website báo cáo tĩnh bằng Hugo và publish qua GitHub Pages.
- Kiểm tra từng phần trước khi hoàn thiện báo cáo thực tập.

---

### Kế hoạch công việc trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Ôn lại các chủ đề AWS cốt lõi đã học:<br>&emsp; + IAM và EC2.<br>&emsp; + VPC, S3 và RDS.<br>&emsp; + CloudWatch và AWS Budgets. | 30/11/2026 | 30/11/2026 | [AWS Cloud Journey](https://cloudjourney.awsfcaj.com/)<br>[Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |
| 3 | - Xem lại những khái niệm chính về AWS Backup, AWS WAF, AWS Lambda, Amazon ECS và AWS CloudFormation. | 01/12/2026 | 01/12/2026 | [Optimizing the System on AWS](https://cloudjourney.awsfcaj.com/3-optimize/)<br>[Container Services on AWS](https://cloudjourney.awsfcaj.com/5-container/) |
| 4 | - Rà soát luồng ứng dụng và kiến trúc end-to-end của Tindy.<br>- Xác nhận frontend được phân phối qua CloudFront và S3, API chạy trên ECS/Fargate phía sau ALB, còn dữ liệu PostgreSQL được lưu trong Amazon RDS.<br>- Kiểm tra dependency giữa các CloudFormation Stack, IAM permission, Security Group, health check, log, integration và khả năng recovery hoặc cleanup.<br>- Theo dõi các user flow chính gồm sign-in, onboarding, quản lý profile, tìm project, recruitment và messaging.<br>- Tìm hiểu Amazon Route 53 qua cách hosted zone và DNS record điều hướng domain Tindy đến entry point của ứng dụng. | 02/12/2026 | 02/12/2026 | [Tổng quan Workshop Tindy](../../5-Workshop/5.1-Overview/)<br>[AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)<br>[Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) |
| 5 | - Tìm hiểu Hugo tạo website tĩnh từ các tệp Markdown như thế nào.<br>- Kiểm tra cấu trúc thư mục và các liên kết điều hướng nội bộ giữa các trang.<br>- Nghiên cứu cách host và publish website báo cáo trên GitHub Pages.<br>- Học AWS Secrets Manager bằng cách lưu database secret mẫu và xem ứng dụng lấy secret mà không hardcode credential. | 03/12/2026 | 03/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages)<br>[AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 6 | - Kiểm tra độ chính xác của nội dung và chất lượng trình bày trên website báo cáo.<br>- Tổng hợp kết quả học tập để chuẩn bị nộp báo cáo thực tập. | 04/12/2026 | 04/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages) |

---

### Kết quả đạt được

- Củng cố toàn bộ kiến thức AWS và tài liệu trọng tâm đã học trong kỳ thực tập.
- Liên hệ các AWS service đã học với vai trò của chúng trong hệ thống Tindy.
- Theo dõi kiến trúc Tindy từ CloudFront và S3 frontend qua ALB, ECS/Fargate API đến database PostgreSQL trên Amazon RDS.
- Rà soát các service hỗ trợ lưu trữ media, xử lý PDF, integration, logging và notification vận hành.
- Xác nhận quan hệ, thứ tự triển khai và Outputs của các CloudFormation Stack.
- Kiểm tra IAM Role, permission boundary, Security Group và nguyên tắc least privilege trong ứng dụng và quy trình deploy.
- Xem xét health check, CloudWatch Logs, tín hiệu monitoring và mức độ sẵn sàng vận hành của các thành phần đã triển khai.
- Đối chiếu các workflow chính của Tindy—sign-in, onboarding, quản lý profile, tìm project, recruitment và messaging—với các thành phần ứng dụng, hạ tầng liên quan.
- Lập checklist để nhận diện thiếu sót cấu hình, integration chưa hoàn thiện, yêu cầu cleanup và các điểm cần cân nhắc khi recovery.
- Nâng cao khả năng đánh giá ứng dụng cloud như một hệ thống tích hợp thay vì xem từng AWS service riêng biệt.
- Cải thiện cách tổ chức nội dung Markdown, internal link, cấu trúc Hugo và tài liệu deploy trên GitHub Pages.
- Sắp xếp tài liệu tham khảo, cập nhật Worklog và chuẩn bị báo cáo cho lần rà soát cuối.
