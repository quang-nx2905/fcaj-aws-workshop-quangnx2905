---
title: "Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

# Tối ưu chi phí AWS và củng cố kiến thức — AWS Compute Optimizer và Cost Anomaly Detection

### Mục tiêu trong tuần

- Hiểu cách AWS Cost Explorer phân tích và phân loại chi phí sử dụng trên AWS.
- Tìm hiểu các cách tiết kiệm chi phí và quản lý tài nguyên có kỷ luật hơn.
- Thực hành chọn cấu hình EC2 vừa với nhu cầu để hạn chế lãng phí tài nguyên.
- Ôn lại và sắp xếp các chủ đề AWS đã học trong những tuần trước.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét AWS Cost Explorer và vai trò giúp minh bạch hóa chi phí.<br>- Học cách tra cứu chi phí AWS theo dịch vụ và khoảng thời gian.<br>- Làm quen với biểu đồ trực quan và báo cáo mức sử dụng. | 23/11/2026 | 23/11/2026 | [AWS Cost Visualization Workshop](https://000034.awsfcaj.com/)<br>[AWS Cost Explorer Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |
| 3 | - Thực hiện theo hướng dẫn AWS Cost Explorer về:<br>&emsp; + Xem chi phí theo ngày và tháng.<br>&emsp; + Lọc khoản chi theo AWS service.<br>&emsp; + Dùng Group by để sắp xếp nhóm chi phí.<br>- Học cách xem cả chi phí thực tế và chi phí dự báo. | 24/11/2026 | 24/11/2026 | [AWS Cost Explorer Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |
| 4 | - Tìm hiểu các cách giảm chi phí khi vận hành workload Amazon EC2.<br>- Học cách ghép Instance Type với nhu cầu workload thực tế.<br>- Thực hành phát hiện và dừng tài nguyên nhàn rỗi khi phù hợp.<br>- Khám phá AWS Compute Optimizer qua một đề xuất mẫu cho EC2 và xem mức sử dụng ảnh hưởng đến việc right-size ra sao. | 25/11/2026 | 25/11/2026 | [EC2 Resource Optimization Workshop](https://000032.awsfcaj.com/)<br>[AWS Cost Optimization](https://aws.amazon.com/aws-cost-management/cost-optimization/)<br>[AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html) |
| 5 | - Xem xét các nguyên tắc quản lý chi phí cloud trên AWS.<br>- Ôn lại AWS Budgets và cấu hình cảnh báo ngân sách.<br>- Tìm hiểu việc theo dõi mức dùng tài nguyên giúp giảm các khoản phí không cần thiết thế nào.<br>- Học AWS Cost Anomaly Detection bằng cách tạo monitor đơn giản và xem mức tăng chi phí bất thường tạo alert ra sao. | 26/11/2026 | 26/11/2026 | [AWS Cost and Usage Management](https://000064.awsfcaj.com/)<br>[AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-costs-with-aws-cost-anomaly-detection.html) |

---

### Kết quả đạt được

- Hiểu AWS Cost Explorer trực quan hóa và phân tích chi phí sử dụng của các dịch vụ AWS.
- Làm quen với những tùy chọn phân tích chính của Cost Explorer:
  - **Granularity:** Hiển thị chi phí theo khoảng thời gian như ngày hoặc tháng.
  - **Filter:** Thu hẹp dữ liệu chi tiêu theo service hoặc thuộc tính được chọn.
  - **Group by:** Gom các khoản chi thành nhóm logic để dễ kiểm tra.
- Biết cách xem chi phí đã phát sinh và chi phí AWS dự kiến.
- Nhận ra chọn EC2 Instance Type đúng với workload giúp hạn chế cấp dư tài nguyên.
- Hình thành thói quen tiết kiệm như dừng tài nguyên nhàn rỗi và kiểm tra chi phí định kỳ.
- Củng cố hiểu biết về sự phối hợp giữa AWS Budgets và Cost Explorer trong kiểm soát chi phí cloud.
