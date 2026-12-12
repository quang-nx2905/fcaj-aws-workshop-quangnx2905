---
title: "Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

# Điện toán serverless với AWS Lambda và Container — Amazon ECR và Amazon API Gateway

### Mục tiêu trong tuần

- Hiểu mô hình AWS Lambda và cách chạy code mà không phải quản lý máy chủ bên dưới.
- Tìm hiểu Docker và những khái niệm cơ bản của Container.
- Khám phá Amazon ECS cùng quy trình triển khai ứng dụng containerized.
- So sánh đặc điểm và trường hợp sử dụng của EC2, Lambda và ECS.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét AWS Lambda và vị trí của dịch vụ trong kiến trúc cloud hiện đại.<br>- Khám phá Serverless Computing và cơ chế chạy code theo event.<br>- Làm quen với Lambda Function và Trigger. | 02/11/2026 | 02/11/2026 | [AWS Lambda Workshop](https://000022.awsfcaj.com/)<br>[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 3 | - Thực hiện các bài Lambda về:<br>&emsp; + Tạo Lambda Function.<br>&emsp; + Chọn runtime programming language.<br>&emsp; + Theo dõi các ví dụ thực hành có hướng dẫn.<br>&emsp; + Kiểm thử function và xem output thực thi.<br>- Học cách kiểm tra execution log của Lambda trên Amazon CloudWatch. | 03/11/2026 | 03/11/2026 | [AWS Lambda Workshop](https://000022.awsfcaj.com/)<br>[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 4 | - Tìm hiểu Docker và nguyên tắc nền tảng của công nghệ Container.<br>- Phân biệt Docker Image với Docker Container.<br>- Đối chiếu Container và máy ảo truyền thống (VM).<br>- Thực hành các lệnh Docker cơ bản theo tài liệu chính thức. | 04/11/2026 | 04/11/2026 | [Docker Workshop](https://000015.awsfcaj.com/)<br>[Docker Documentation](https://docs.docker.com/get-started/) |
| 5 | - Tìm hiểu Amazon ECS và cơ chế điều phối Container trên AWS.<br>- Nắm các thành phần chính của ECS:<br>&emsp; + Cluster.<br>&emsp; + Task Definition.<br>&emsp; + Service.<br>- Hiểu AWS Fargate chạy Container mà không cần tự tạo server EC2.<br>- Khám phá Amazon Elastic Container Registry (ECR) bằng cách tạo repository, push Docker image mẫu và liên kết image URI với ECS task definition. | 05/11/2026 | 05/11/2026 | [Amazon ECS Workshop](https://000016.awsfcaj.com/)<br>[Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)<br>[Amazon Elastic Container Registry (ECR)](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| 6 | - Thực hiện theo hướng dẫn deploy ứng dụng bằng Amazon ECS.<br>- Tìm hiểu cách Container Image kết hợp với Task Definition.<br>- So sánh EC2, Lambda và ECS để xác định lựa chọn compute phù hợp cho từng trường hợp.<br>- Học Amazon API Gateway bằng cách tạo HTTP API endpoint đơn giản và xem cách endpoint gọi Lambda function. | 06/11/2026 | 06/11/2026 | [Amazon ECS Workshop](https://000016.awsfcaj.com/)<br>[AWS Compute Services](https://aws.amazon.com/products/compute/)<br>[Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |

---

### Kết quả đạt được

- Hiểu AWS Lambda chạy code theo event mà không cần tự quản trị server.
- Nắm các khái niệm Lambda Function, Trigger và cách xác minh kết quả thực thi.
- Biết Docker đóng gói ứng dụng cùng các dependency runtime thành Container có thể di chuyển.
- Phân biệt rõ Docker Image và Docker Container.
- Nắm các thành phần chính của Amazon ECS:
  - **Cluster:** Nhóm logic dùng để tổ chức các Task và Service.
  - **Task Definition:** Bản mô tả cấu hình và tài nguyên cần thiết cho Container.
  - **Service:** Đảm bảo số lượng Task đang chạy được duy trì theo mong muốn.
- Hiểu AWS Fargate cho phép chạy Container mà không phải quản lý EC2 Instance.
- Phân biệt được khác nhau chính và trường hợp sử dụng của EC2, Lambda và ECS.
