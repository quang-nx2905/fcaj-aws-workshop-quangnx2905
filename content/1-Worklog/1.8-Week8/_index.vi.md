---
title: "Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

# Điện toán phi máy chủ với AWS Lambda và công nghệ Container

### Mục tiêu trong tuần

- Nắm bắt mô hình AWS Lambda và cách thực thi mã nguồn mà không cần tự quản trị máy chủ.
- Làm quen với Docker cùng nền tảng công nghệ Container.
- Nghiên cứu Amazon ECS và quy trình triển khai ứng dụng dựa trên Container.
- Phân biệt rõ đặc điểm và phạm vi áp dụng giữa EC2, Lambda và ECS.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu khái niệm AWS Lambda và vai trò trong kiến trúc cloud.<br>- Tìm hiểu mô hình Serverless Computing và cơ chế kích hoạt hàm theo sự kiện.<br>- Làm quen với Lambda Function và Trigger. | 02/11/2026 | 02/11/2026 | [AWS Lambda Workshop](https://000022.awsfcaj.com/)<br>[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 3 | - Tham khảo bài hướng dẫn thực hành với AWS Lambda:<br>&emsp; + Khởi tạo Lambda Function.<br>&emsp; + Lựa chọn môi trường ngôn ngữ lập trình.<br>&emsp; + Tìm hiểu ví dụ thực hành.<br>&emsp; + Kiểm thử hàm và kiểm tra kết quả thực thi.<br>- Học cách tra cứu nhật ký chạy của Lambda trên CloudWatch. | 03/11/2026 | 03/11/2026 | [AWS Lambda Workshop](https://000022.awsfcaj.com/)<br>[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 4 | - Khám phá Docker và nguyên lý của công nghệ Container.<br>- Phân biệt khái niệm Docker Image và Docker Container.<br>- So sánh sự khác nhau giữa Container và máy ảo (VM).<br>- Thực hành làm quen với các câu lệnh Docker căn bản qua hướng dẫn. | 04/11/2026 | 04/11/2026 | [Docker Workshop](https://000015.awsfcaj.com/)<br>[Docker Documentation](https://docs.docker.com/get-started/) |
| 5 | - Nghiên cứu Amazon ECS và cách điều phối Container trên AWS.<br>- Làm quen với các khái niệm trọng tâm trong ECS:<br>&emsp; + Cluster.<br>&emsp; + Task Definition.<br>&emsp; + Service.<br>- Tìm hiểu AWS Fargate giúp vận hành Container mà không cần quản lý hạ tầng máy chủ.<br>- Học Amazon Elastic Container Registry (ECR): Tạo repository, push một Docker image mẫu và gắn image URI vào ECS task definition. | 05/11/2026 | 05/11/2026 | [Amazon ECS Workshop](https://000016.awsfcaj.com/)<br>[Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)<br>[Amazon Elastic Container Registry (ECR)](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| 6 | - Theo dõi hướng dẫn triển khai ứng dụng trên Amazon ECS.<br>- Nắm cách kết hợp Container Image và Task Definition.<br>- Đối chiếu giữa EC2, Lambda và ECS để xác định tình huống sử dụng phù hợp cho từng dịch vụ.<br>- Học Amazon API Gateway: Tạo một HTTP API endpoint đơn giản và tìm hiểu cách endpoint gọi Lambda function. | 06/11/2026 | 06/11/2026 | [Amazon ECS Workshop](https://000016.awsfcaj.com/)<br>[AWS Compute Services](https://aws.amazon.com/products/compute/)<br>[Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |

---

### Kết quả đạt được

- Hiểu rõ AWS Lambda hỗ trợ chạy mã nguồn theo sự kiện mà không phải tự vận hành máy chủ.
- Thành thạo các khái niệm Lambda Function, Trigger và quy trình kiểm tra kết quả thực thi.
- Biết cách Docker đóng gói ứng dụng cùng toàn bộ thư viện phụ thuộc vào trong Container.
- Phân biệt rành mạch vai trò của Docker Image và Docker Container.
- Nắm vững các thành phần cấu trúc chính của Amazon ECS:
  - **Cluster:** Cụm tài nguyên quản lý tập trung các Task và Service.
  - **Task Definition:** Bản mô tả cấu hình cần thiết để khởi chạy Container.
  - **Service:** Cơ chế duy trì ổn định số lượng Task đang hoạt động.
- Hiểu cách AWS Fargate loại bỏ nhu cầu tự quản trị máy chủ EC2 khi chạy Container.
- Phân biệt được sự khác nhau cốt lõi giữa EC2, Lambda và ECS cũng như mục đích ứng dụng của mỗi dịch vụ.
