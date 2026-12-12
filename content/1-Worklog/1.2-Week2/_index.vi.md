---
title: "Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: "<b>1.2. </b>"
---

# Quản trị danh tính và quyền truy cập bằng AWS IAM — IAM Access Analyzer và AWS STS

### Mục tiêu trong tuần

- Hiểu cách AWS IAM quản lý danh tính và điều phối quyền truy cập trong AWS.
- Nắm các khái niệm nền tảng gồm IAM Users, Groups, Policies và Roles.
- Thực hành những quy trình phổ biến để tạo người dùng và cấp quyền.
- Củng cố kiến thức bảo vệ tài khoản AWS và quản lý quyền an toàn.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét mục đích và cách hoạt động cơ bản của AWS IAM.<br>- Tìm hiểu cách tổ chức IAM Users và IAM Groups.<br>- So sánh Root User với các IAM User thông thường. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html) |
| 3 | - Tìm hiểu cách IAM Policies mô tả và cấp quyền truy cập.<br>- Xem xét các managed policy như ReadOnlyAccess và AdministratorAccess.<br>- Thực hành kiểm tra, xác nhận quyền đã gán cho người dùng.<br>- Dùng IAM Access Analyzer để rà soát policy và phát hiện quyền hoặc quyền truy cập rộng hơn dự kiến. | 22/09/2026 | 22/09/2026 | [IAM Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)<br>[AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) |
| 4 | - Thực hành các bài AWS IAM về:<br>&emsp; + Tạo IAM User.<br>&emsp; + Tạo IAM Group.<br>&emsp; + Đưa User vào Group.<br>&emsp; + Gắn policy cấp quyền cho Group.<br>- Thử đăng nhập bằng tài khoản IAM User. | 23/09/2026 | 23/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Documentation](https://docs.aws.amazon.com/iam/) |
| 5 | - Khám phá IAM Roles và các trường hợp AWS sử dụng role.<br>- Thực hiện theo hướng dẫn tạo IAM Role và chuyển đổi role.<br>- Hiểu vì sao EC2 và các dịch vụ AWS khác dùng IAM Role để truy cập tài nguyên an toàn.<br>- Tìm hiểu AWS Security Token Service (STS), gồm cơ chế IAM Role cấp thông tin xác thực tạm thời, và thực hành switch role cơ bản. | 24/09/2026 | 24/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)<br>[AWS Security Token Service (STS)](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) |
| 6 | - Ôn lại quy trình quản lý User, Group, Policy và Role.<br>- Tìm hiểu nguyên tắc Least Privilege.<br>- Xem lại cách MFA góp phần bảo vệ tài khoản AWS.<br>- Ghi chép và tổng hợp các nội dung chính trong tuần. | 25/09/2026 | 25/09/2026 | [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[AWS IAM Workshop](https://000002.awsfcaj.com/) |

---

### Kết quả đạt được

- Hiểu AWS IAM là dịch vụ trung tâm dùng để quản lý danh tính và kiểm soát quyền đến các tài nguyên AWS.
- Phân biệt rõ cách vận hành của Root User và IAM User.
- Nắm được bốn thành phần cơ bản của IAM:
  - **IAM User:** Danh tính đại diện cho một cá nhân hoặc ứng dụng làm việc với AWS.
  - **IAM Group:** Tập hợp IAM User được quản lý bằng các policy dùng chung.
  - **IAM Policy:** Tài liệu JSON quy định hành động nào được phép hoặc bị từ chối trên tài nguyên AWS.
  - **IAM Role:** Cơ chế cung cấp quyền tạm thời cho người dùng hoặc dịch vụ đáng tin cậy.
- Biết cách tạo User, sắp xếp Group và gắn quyền thông qua các bài thực hành AWS.
- Hiểu IAM Role giúp EC2 và các dịch vụ khác truy cập tài nguyên mà không cần nhúng thông tin xác thực.
- Củng cố nhận thức về MFA và việc cấp quyền có kiểm soát để tăng an toàn tài khoản AWS.
