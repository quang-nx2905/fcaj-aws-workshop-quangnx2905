---
title: "Tuần 12"
date: 2026-11-29
weight: 12
chapter: false
pre: "<b>1.12. </b>"
---

# Hệ thống hóa kiến thức, kiểm tra hệ thống Tindy và hoàn thiện báo cáo thực tập

### Mục tiêu trong tuần

- Hệ thống lại toàn bộ kiến thức AWS đã tích lũy trong suốt kỳ thực tập.
- Thực hiện kiểm tra end-to-end ứng dụng Tindy và toàn bộ các thành phần AWS liên quan.
- Rà soát, biên tập lại nội dung Worklog cùng các tài liệu tham khảo.
- Làm quen với quy trình xây dựng website báo cáo bằng Hugo và xuất bản qua GitHub Pages.
- Kiểm tra toàn diện và chuẩn bị hoàn chỉnh các mục của báo cáo thực tập.

---

### Kế hoạch công việc trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Hệ thống lại các mảng kiến thức AWS đã tiếp thu:<br>&emsp; + IAM và EC2.<br>&emsp; + VPC, S3 và RDS.<br>&emsp; + CloudWatch và AWS Budgets. | 30/11/2026 | 30/11/2026 | [AWS Cloud Journey](https://cloudjourney.awsfcaj.com/)<br>[Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |
| 3 | - Ôn tập lại nhóm kiến thức về AWS Backup, AWS WAF, Lambda, ECS và CloudFormation. | 01/12/2026 | 01/12/2026 | [Optimizing the System on AWS](https://cloudjourney.awsfcaj.com/3-optimize/)<br>[Container Services on AWS](https://cloudjourney.awsfcaj.com/5-container/) |
| 4 | - Kiểm tra kiến trúc end-to-end và luồng hoạt động của ứng dụng Tindy.<br>- Xác minh frontend được phân phối qua CloudFront và S3, API chạy trên ECS/Fargate phía sau ALB, cùng dữ liệu PostgreSQL trên Amazon RDS.<br>- Rà soát sự phụ thuộc giữa các CloudFormation Stack, quyền IAM, Security Group, health check, log, các tích hợp và khả năng khôi phục hoặc dọn dẹp hệ thống.<br>- Kiểm tra các luồng chính gồm đăng nhập, onboarding, quản lý hồ sơ, tìm dự án, tuyển thành viên và nhắn tin.<br>- Học Amazon Route 53: Tìm hiểu hosted zone và DNS record trỏ domain Tindy đến entry point của ứng dụng. | 02/12/2026 | 02/12/2026 | [Tổng quan Workshop Tindy](../../5-Workshop/5.1-Overview/)<br>[AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)<br>[Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) |
| 5 | - Tìm hiểu cách dùng Hugo để dựng website tĩnh từ các tệp Markdown.<br>- Rà soát lại bố cục thư mục và hệ thống liên kết điều hướng giữa các trang.<br>- Học cách triển khai website báo cáo lên GitHub Pages.<br>- Học AWS Secrets Manager: Lưu một database secret mẫu và tìm hiểu ứng dụng lấy secret mà không hardcode thông tin xác thực. | 03/12/2026 | 03/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages)<br>[AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 6 | - Rà soát chi tiết nội dung và hình thức trình bày của website báo cáo.<br>- Tổng hợp kết quả học tập để sẵn sàng nộp báo cáo thực tập. | 04/12/2026 | 04/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages) |

---

### Kết quả đạt được

- Hệ thống hóa toàn bộ kiến thức AWS và tài liệu trọng tâm đã học trong suốt kỳ thực tập.
- Liên kết các dịch vụ AWS đã học với vai trò cụ thể của từng dịch vụ trong hệ thống Tindy.
- Theo dõi kiến trúc end-to-end của Tindy từ CloudFront và S3 frontend đến ALB, ECS/Fargate API và cơ sở dữ liệu PostgreSQL trên Amazon RDS.
- Rà soát các dịch vụ hỗ trợ lưu trữ media, xử lý PDF, tích hợp hệ thống, ghi log và gửi thông báo vận hành.
- Kiểm tra mối quan hệ, thứ tự triển khai và Outputs giữa các CloudFormation Stack.
- Rà soát IAM Role, phạm vi quyền, Security Group và nguyên tắc cấp quyền tối thiểu trong ứng dụng cũng như quy trình deploy.
- Kiểm tra health check, CloudWatch Logs, các tín hiệu giám sát và mức độ sẵn sàng vận hành của những thành phần đã triển khai.
- Đối chiếu các luồng chính của Tindy gồm đăng nhập, onboarding, quản lý hồ sơ, tìm dự án, tuyển thành viên và nhắn tin với các thành phần ứng dụng, hạ tầng tương ứng.
- Xây dựng checklist để phát hiện thiếu sót cấu hình, tích hợp chưa hoàn chỉnh, yêu cầu cleanup và các điểm cần lưu ý khi khôi phục hệ thống.
- Nâng cao khả năng đánh giá một ứng dụng cloud như một hệ thống tích hợp thay vì xem xét từng dịch vụ AWS riêng lẻ.
- Cải thiện kỹ năng sắp xếp nội dung Markdown, liên kết nội bộ, cấu trúc Hugo và tài liệu triển khai trên GitHub Pages.
- Sắp xếp tài liệu tham khảo, cập nhật hoàn chỉnh Worklog và chuẩn bị báo cáo thực tập cho bước rà soát cuối cùng.
