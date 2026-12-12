---
title: "Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

# Tự động hóa triển khai và hạ tầng bằng AWS CloudFormation — AWS CodeBuild và AWS CodePipeline

### Mục tiêu trong tuần

- Hiểu AWS CloudFormation dùng để tạo và quản lý các tài nguyên hạ tầng AWS như thế nào.
- Làm quen với tư duy Infrastructure as Code (IaC).
- Tìm hiểu cấu trúc và mối liên hệ giữa CloudFormation Template với Stack.
- Khám phá các bước tạo, cập nhật và xóa tài nguyên bằng CloudFormation.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét AWS CloudFormation và các khả năng chính của dịch vụ.<br>- Tìm hiểu khái niệm Infrastructure as Code (IaC).<br>- Đánh giá lợi ích của việc mô tả và quản lý nhiều tài nguyên AWS trong một Template. | 09/11/2026 | 09/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 3 | - Khám phá cách CloudFormation Template tương ứng với Stack được triển khai.<br>- Làm quen với việc viết Template bằng YAML hoặc JSON.<br>- Tìm hiểu các phần chính trong Template:<br>&emsp; + Parameters.<br>&emsp; + Resources.<br>&emsp; + Outputs. | 10/11/2026 | 10/11/2026 | [CloudFormation Template Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/template-anatomy.html)<br>[AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 4 | - Thực hiện các bài CloudFormation về:<br>&emsp; + Chuẩn bị tệp Template.<br>&emsp; + Tạo Stack.<br>&emsp; + Theo dõi trạng thái tạo Stack.<br>&emsp; + Kiểm tra các tài nguyên AWS đã được cấp phát.<br>- Hiểu cách CloudFormation đọc Template để dựng hạ tầng.<br>- Tìm hiểu AWS CodeBuild bằng cách tạo build project đơn giản và xem code được biên dịch, kiểm thử trong môi trường được quản lý. | 11/11/2026 | 11/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) |
| 5 | - Tìm hiểu cách cập nhật CloudFormation Stack sau khi sửa Template.<br>- Khám phá Change Sets để xem trước thay đổi trước khi áp dụng.<br>- Học cách theo dõi các event trong lúc Stack được cập nhật.<br>- Tìm hiểu AWS CodePipeline và các stage source, build, deploy cơ bản khi pipeline gắn với thay đổi hạ tầng. | 12/11/2026 | 12/11/2026 | [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) |
| 6 | - Thực hành xóa CloudFormation Stack khi không còn cần các tài nguyên bên trong.<br>- Xem xét cách CloudFormation dọn dẹp tài nguyên và xử lý retention policy trong quá trình xóa. | 13/11/2026 | 13/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |

---

### Kết quả đạt được

- Hiểu AWS CloudFormation tự động tạo và quản lý tài nguyên AWS bằng các tệp cấu hình khai báo.
- Nắm bản chất IaC: dùng code để quản lý hạ tầng thay vì tạo thủ công từng tài nguyên.
- Làm quen với các khái niệm chính của CloudFormation:
  - **Template:** Tệp YAML hoặc JSON mô tả tài nguyên AWS và cấu hình của chúng.
  - **Stack:** Tập hợp thống nhất các tài nguyên được CloudFormation triển khai và quản lý.
  - **Parameters:** Giá trị đầu vào có thể điều chỉnh khi tạo hoặc cập nhật Stack.
  - **Resources:** Các khai báo chỉ rõ tài nguyên AWS cần cấp phát.
  - **Outputs:** Những giá trị hoặc thông tin được hiển thị sau khi Stack triển khai.
- Biết quy trình chuẩn bị Template, deploy Stack và kiểm tra trạng thái qua bài hướng dẫn.
- Hiểu Stack thay đổi theo Template như thế nào và Change Sets hỗ trợ xem trước tác động ra sao.
- Biết cách gỡ Stack và xác nhận việc dọn dẹp tài nguyên khi kết thúc môi trường.
- Nhận ra CloudFormation giúp triển khai và quản lý hạ tầng AWS đồng nhất, lặp lại được.
