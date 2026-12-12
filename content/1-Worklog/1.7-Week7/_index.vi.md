---
title: "Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

# Sao lưu dữ liệu và bảo mật ứng dụng web với AWS — AWS KMS và Amazon GuardDuty

### Mục tiêu trong tuần

- Hiểu cách AWS Backup tập trung hóa và tự động hóa việc sao lưu trên AWS.
- Làm quen với Backup Vault, Backup Plan và các bước phục hồi dữ liệu.
- Tìm hiểu AWS WAF cùng vai trò bảo vệ ứng dụng web trước traffic không mong muốn.
- Thực hành quản lý policy sao lưu và kiểm soát request gửi đến ứng dụng web.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Xem xét mục đích và các khả năng chính của AWS Backup.<br>- Tìm hiểu Backup Vault, Backup Plan và Recovery Point.<br>- Khảo sát các tài nguyên AWS được hỗ trợ như EC2, EBS và RDS.<br>- Học AWS Key Management Service (KMS), gồm cách KMS key mã hóa dữ liệu backup và các quyền cơ bản cần có để dùng key. | 26/10/2026 | 26/10/2026 | [AWS Backup Workshop](https://000013.awsfcaj.com/)<br>[AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)<br>[AWS Key Management Service (KMS)](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | - Thực hiện bài hướng dẫn AWS Backup về:<br>&emsp; + Tạo Backup Vault.<br>&emsp; + Xây dựng Backup Plan.<br>&emsp; + Chọn tài nguyên cần bảo vệ.<br>&emsp; + Lập lịch backup tự động.<br>- Học cách theo dõi trạng thái các backup job. | 27/10/2026 | 27/10/2026 | [AWS Backup Workshop](https://000013.awsfcaj.com/) |
| 4 | - Khám phá các bước khôi phục dữ liệu từ backup hiện có.<br>- Tìm hiểu Recovery Point và Restore Job.<br>- Học cách xác minh backup và cấu hình thời gian retention. | 28/10/2026 | 28/10/2026 | [AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)<br>[AWS Backup Workshop](https://000013.awsfcaj.com/) |
| 5 | - Tìm hiểu AWS WAF như một dịch vụ bảo mật ở tầng ứng dụng.<br>- Khảo sát Web ACL và các bộ rule bảo vệ ứng dụng web.<br>- Hiểu cách AWS WAF kiểm tra HTTP và HTTPS traffic đi vào. | 29/10/2026 | 29/10/2026 | [AWS WAF Workshop](https://000026.awsfcaj.com/)<br>[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) |
| 6 | - Thực hành tạo Web ACL và gắn các rule bảo mật.<br>- Ôn lại các action của AWS WAF:<br>&emsp; + Allow.<br>&emsp; + Block.<br>&emsp; + Count.<br>- Học cách theo dõi request web bị chặn.<br>- Ghi chép và tổng hợp kiến thức chính trong tuần.<br>- Tìm hiểu Amazon GuardDuty bằng cách bật detector cơ bản và xem mục đích của security finding, không thực hiện điều tra nâng cao. | 30/10/2026 | 30/10/2026 | [AWS WAF Workshop](https://000026.awsfcaj.com/)<br>[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)<br>[Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) |

---

### Kết quả đạt được

- Hiểu AWS Backup giúp quản lý tập trung việc sao lưu và phục hồi dữ liệu trên AWS.
- Nắm các thành phần cốt lõi của AWS Backup:
  - **Backup Vault:** Kho chuyên dụng để lưu và sắp xếp backup.
  - **Backup Plan:** Policy quy định lịch, rule và thời gian lưu giữ backup.
  - **Recovery Point:** Bản sao tại một thời điểm, ghi lại trạng thái đã lưu của tài nguyên.
- Biết cách tạo Backup Plan, chọn tài nguyên và theo dõi backup job qua bài hướng dẫn.
- Hiểu quy trình phục hồi dữ liệu từ backup khi cần khắc phục sự cố.
- Nhận biết AWS WAF bảo vệ web application bằng việc kiểm tra và lọc HTTP/HTTPS request.
- Làm quen với Web ACL và ba action Allow, Block, Count.
- Hiểu rõ hơn việc kết hợp backup định kỳ với lọc request giúp bảo vệ workload AWS.
