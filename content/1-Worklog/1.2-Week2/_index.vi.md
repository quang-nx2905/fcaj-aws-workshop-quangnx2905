---
title: "Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: "<b>1.2. </b>"
---

# Quản lý định danh và phân quyền truy cập với AWS IAM

### Mục tiêu trong tuần

- Hiểu rõ vai trò của AWS IAM trong việc quản trị danh tính và kiểm soát quyền truy cập trên AWS.
- Làm quen với các khái niệm IAM Users, Groups, Policies và Roles.
- Thực hành quy trình quản lý người dùng và phân quyền theo hướng dẫn chuẩn.
- Nâng cao hiểu biết về bảo vệ tài khoản và các nguyên tắc vận hành AWS an toàn.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu tổng quan về AWS IAM và mục đích sử dụng.<br>- Tìm hiểu cấu trúc của IAM Users và IAM Groups.<br>- Phân biệt sự khác nhau giữa tài khoản Root User và IAM User. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html) |
| 3 | - Tìm hiểu cơ chế phân quyền thông qua IAM Policies.<br>- Khảo sát các bộ quyền mẫu như ReadOnlyAccess và AdministratorAccess.<br>- Học cách kiểm tra và đánh giá phạm vi quyền của người dùng.<br>- Học IAM Access Analyzer: Rà soát một policy và dùng Access Analyzer để phát hiện quyền hoặc quyền truy cập rộng hơn dự kiến. | 22/09/2026 | 22/09/2026 | [IAM Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)<br>[AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) |
| 4 | - Thực hành theo bài hướng dẫn trên AWS IAM:<br>&emsp; + Khởi tạo IAM User.<br>&emsp; + Khởi tạo IAM Group.<br>&emsp; + Gán User vào Group tương ứng.<br>&emsp; + Cấp phát quyền cho Group.<br>- Làm quen với thao tác đăng nhập hệ thống bằng tài khoản IAM. | 23/09/2026 | 23/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Documentation](https://docs.aws.amazon.com/iam/) |
| 5 | - Nghiên cứu khái niệm IAM Roles và tình huống sử dụng trên AWS.<br>- Theo dõi hướng dẫn tạo IAM Role và thao tác chuyển đổi vai trò (Switch Role).<br>- Giải thích lý do EC2 hay các dịch vụ AWS khác cần IAM Role để truy xuất tài nguyên.<br>- Học AWS Security Token Service (STS): Tìm hiểu IAM Role cấp thông tin xác thực tạm thời và thực hành quy trình switch role đơn giản. | 24/09/2026 | 24/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)<br>[AWS Security Token Service (STS)](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) |
| 6 | - Hệ thống hóa quy trình quản trị User, Group, Policy và Role.<br>- Tìm hiểu nguyên tắc cấp quyền tối thiểu (Least Privilege).<br>- Ôn lại cách thiết lập MFA để tăng cường an toàn tài khoản.<br>- Tổng hợp và ghi chép kiến thức trọng tâm trong tuần. | 25/09/2026 | 25/09/2026 | [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[AWS IAM Workshop](https://000002.awsfcaj.com/) |

---

### Kết quả đạt được

- Hiểu rõ AWS IAM là dịch vụ trung tâm để quản lý người dùng và kiểm soát quyền truy cập vào hệ sinh thái AWS.
- Phân biệt rành mạch vai trò và giới hạn giữa Root User và IAM User.
- Nắm vững bốn thành phần nền tảng của IAM:
  - **IAM User:** Tài khoản định danh cấp cho cá nhân hoặc ứng dụng.
  - **IAM Group:** Nhóm tập hợp nhiều người dùng để quản lý quyền đồng bộ.
  - **IAM Policy:** Tài liệu quy định chi tiết những hành động được phép hoặc bị từ chối.
  - **IAM Role:** Cơ chế cấp quyền tạm thời cho người dùng hoặc dịch vụ khi cần thiết.
- Nắm chắc quy trình tạo User, Group và gán quyền dựa theo tài liệu hướng dẫn của AWS.
- Hiểu cách IAM Role ủy quyền an toàn cho các dịch vụ như EC2 tương tác với tài nguyên khác.
- Nhận thức đầy đủ hơn về việc kết hợp MFA và phân quyền hợp lý để bảo vệ tài khoản AWS.
