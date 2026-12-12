---
title: "Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

# Tối ưu chi phí AWS và hệ thống hóa kiến thức

### Mục tiêu trong tuần

- Nắm bắt cách sử dụng AWS Cost Explorer để phân tích chi phí tiêu thụ trên AWS.
- Làm quen với các phương pháp tiết kiệm chi phí và quản lý tài nguyên hiệu quả.
- Biết cách lựa chọn cấu hình EC2 tương thích với nhu cầu thực tế nhằm tránh lãng phí.
- Ôn tập và hệ thống hóa lại toàn bộ kiến thức AWS đã tiếp thu trong các tuần trước.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu tổng quan về AWS Cost Explorer và công dụng trong quản trị chi phí.<br>- Tìm hiểu cách tra cứu chi phí AWS phân tách theo từng dịch vụ và mốc thời gian.<br>- Làm quen với các dạng biểu đồ và báo cáo chi phí trực quan. | 23/11/2026 | 23/11/2026 | [AWS Cost Visualization Workshop](https://000034.awsfcaj.com/)<br>[AWS Cost Explorer Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |
| 3 | - Tham khảo hướng dẫn khai thác tính năng của AWS Cost Explorer:<br>&emsp; + Theo dõi chi phí theo ngày và theo tháng.<br>&emsp; + Lọc dữ liệu chi phí theo từng dịch vụ.<br>&emsp; + Sử dụng Group by để gom nhóm các khoản chi.<br>- Tìm hiểu cách phân biệt chi phí thực tế (Actual) và chi phí dự báo (Forecast). | 24/11/2026 | 24/11/2026 | [AWS Cost Explorer Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |
| 4 | - Khảo sát các giải pháp tối ưu chi phí khi vận hành Amazon EC2.<br>- Học phương pháp lựa chọn Instance Type phù hợp với khối lượng công việc.<br>- Tìm hiểu quy trình rà soát và tắt các tài nguyên nhàn rỗi không còn sử dụng.<br>- Học AWS Compute Optimizer: Xem một đề xuất mẫu cho EC2 và tìm hiểu mức sử dụng ảnh hưởng đến việc chọn cấu hình phù hợp. | 25/11/2026 | 25/11/2026 | [EC2 Resource Optimization Workshop](https://000032.awsfcaj.com/)<br>[AWS Cost Optimization](https://aws.amazon.com/aws-cost-management/cost-optimization/)<br>[AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html) |
| 5 | - Nghiên cứu các phương pháp quản lý chi phí tổng thể trên AWS.<br>- Tìm hiểu cách giám sát mức độ tiêu thụ tài nguyên để hạn chế chi phí phát sinh ngoài ý muốn.<br>- Học AWS Cost Anomaly Detection: Tạo monitor đơn giản và tìm hiểu mức tăng chi phí bất thường có thể tạo cảnh báo như thế nào. | 26/11/2026 | 26/11/2026 | [AWS Cost and Usage Management](https://000064.awsfcaj.com/)<br>[AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-costs-with-aws-cost-anomaly-detection.html) |

---

### Kết quả đạt được

- Hiểu rõ AWS Cost Explorer hỗ trợ trực quan hóa và phân tích chi tiết chi phí sử dụng các dịch vụ AWS.
- Thành thạo các tùy chọn lọc và xem dữ liệu cơ bản của Cost Explorer:
  - **Granularity:** Hiển thị số liệu chi phí theo chu kỳ ngày hoặc tháng.
  - **Filter:** Lọc thông tin chi tiêu theo dịch vụ hoặc các tiêu chí tùy chọn.
  - **Group by:** Phân nhóm dữ liệu chi phí giúp quan sát thuận tiện hơn.
- Biết cách theo dõi cả chi phí thực tế đã phát sinh lẫn mức chi phí dự báo trên AWS.
- Nhận thức được việc chọn cấu hình EC2 Instance vừa vặn với nhu cầu giúp tránh dư thừa tài nguyên.
- Nắm thêm các biện pháp tiết kiệm chi phí thực tế như tắt tài nguyên không dùng đến và thường xuyên kiểm tra các khoản phí phát sinh.
- Hiểu rõ hơn sự bổ trợ giữa AWS Budgets và Cost Explorer trong quy trình kiểm soát chi phí cloud.
