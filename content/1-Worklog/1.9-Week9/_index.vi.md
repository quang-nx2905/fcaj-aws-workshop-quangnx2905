---
title: "Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

# Triển khai và tự động hóa hạ tầng với AWS CloudFormation

### Mục tiêu trong tuần

- Nắm bắt công dụng của AWS CloudFormation trong việc khởi tạo và quản trị tài nguyên AWS.
- Tiếp cận tư duy Hạ tầng dưới dạng mã (Infrastructure as Code - IaC).
- Làm quen với cấu trúc CloudFormation Template và Stack.
- Thực hành quy trình tạo mới, cập nhật và gỡ bỏ tài nguyên thông qua CloudFormation.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu tổng quan về AWS CloudFormation và mục đích sử dụng.<br>- Tìm hiểu khái niệm Infrastructure as Code (IaC).<br>- Đánh giá lợi ích của việc định nghĩa và quản lý nhiều tài nguyên AWS qua một tệp Template duy nhất. | 09/11/2026 | 09/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 3 | - Tìm hiểu mối quan hệ giữa CloudFormation Template và Stack.<br>- Làm quen với cú pháp viết Template bằng định dạng YAML hoặc JSON.<br>- Khảo sát các phân mục cơ bản trong Template:<br>&emsp; + Parameters.<br>&emsp; + Resources.<br>&emsp; + Outputs. | 10/11/2026 | 10/11/2026 | [CloudFormation Template Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/template-anatomy.html)<br>[AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 4 | - Theo dõi bài hướng dẫn triển khai với AWS CloudFormation:<br>&emsp; + Chuẩn bị tệp Template.<br>&emsp; + Khởi tạo Stack.<br>&emsp; + Theo dõi trạng thái triển khai Stack.<br>&emsp; + Kiểm tra các tài nguyên đã được tạo.<br>- Hiểu cách CloudFormation diễn giải Template để cấp phát tài nguyên AWS.<br>- Học AWS CodeBuild: Tạo build project đơn giản và xem cách mã nguồn được biên dịch, kiểm thử trong môi trường quản lý. | 11/11/2026 | 11/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) |
| 5 | - Học quy trình cập nhật CloudFormation Stack khi chỉnh sửa Template.<br>- Làm quen với Change Sets để xem trước các thay đổi trước khi áp dụng.<br>- Nắm cách theo dõi trạng thái trong quá trình cập nhật Stack.<br>- Học AWS CodePipeline: Tìm hiểu các stage source, build và deploy cơ bản của pipeline kết nối với thay đổi hạ tầng. | 12/11/2026 | 12/11/2026 | [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) |
| 6 | - Tìm hiểu thao tác xóa CloudFormation Stack khi hết nhu cầu sử dụng.<br>- Quan sát cách CloudFormation quản lý việc thu hồi và xóa bỏ tài nguyên thuộc Stack. | 13/11/2026 | 13/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |

---

### Kết quả đạt được

- Hiểu rõ AWS CloudFormation hỗ trợ khởi tạo và điều phối tài nguyên AWS thông qua các tệp cấu hình.
- Nắm bắt bản chất của Infrastructure as Code (IaC): quản lý hạ tầng bằng mã cấu hình thay cho thao tác tạo thủ công từng tài nguyên.
- Làm quen với các khái niệm cốt lõi của CloudFormation:
  - **Template:** Tệp cấu hình khai báo các tài nguyên AWS cần triển khai.
  - **Stack:** Tập hợp các tài nguyên được CloudFormation khởi tạo và quản lý như một khối thống nhất.
  - **Parameters:** Các tham số đầu vào có thể tùy biến khi chạy Stack.
  - **Resources:** Phần khai báo chi tiết từng tài nguyên AWS.
  - **Outputs:** Các giá trị đầu ra trả về sau khi triển khai thành công.
- Nắm được các bước chuẩn bị Template, khởi tạo Stack và kiểm tra trạng thái theo hướng dẫn.
- Hiểu cách cập nhật Stack khi sửa đổi Template cũng như vai trò kiểm tra trước của Change Sets.
- Biết quy trình xóa Stack và kiểm tra tài nguyên nhằm tránh sót tài nguyên không dùng đến.
- Nhận thấy CloudFormation giúp quá trình triển khai và bảo trì hạ tầng AWS trở nên đồng bộ, nhất quán hơn.
