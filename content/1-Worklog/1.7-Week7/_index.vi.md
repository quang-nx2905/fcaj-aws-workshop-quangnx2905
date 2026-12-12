---
title: "Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

# Sao lưu dữ liệu và bảo vệ ứng dụng web trên AWS

### Mục tiêu trong tuần

- Nắm bắt cơ chế hoạt động của AWS Backup trong việc sao lưu dữ liệu tập trung trên AWS.
- Làm quen với Backup Vault, Backup Plan và quy trình phục hồi dữ liệu.
- Tìm hiểu AWS WAF và vai trò bảo vệ ứng dụng web trước các lưu lượng độc hại.
- Biết cách quản trị các bản sao lưu cũng như kiểm soát truy cập vào ứng dụng.

---

### Công việc thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 2 | - Nghiên cứu tổng quan về AWS Backup và mục đích sử dụng.<br>- Tìm hiểu các khái niệm Backup Vault, Backup Plan và Recovery Point.<br>- Khảo sát danh sách tài nguyên hỗ trợ sao lưu như EC2, EBS và RDS.<br>- Học AWS Key Management Service (KMS): Tìm hiểu KMS key dùng để mã hóa dữ liệu backup và rà soát quyền cơ bản cần có để sử dụng key. | 26/10/2026 | 26/10/2026 | [AWS Backup Workshop](https://000013.awsfcaj.com/)<br>[AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)<br>[AWS Key Management Service (KMS)](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | - Theo dõi hướng dẫn thao tác trên AWS Backup:<br>&emsp; + Khởi tạo Backup Vault.<br>&emsp; + Thiết lập Backup Plan.<br>&emsp; + Chỉ định tài nguyên cần sao lưu.<br>&emsp; + Lên lịch sao lưu định kỳ.<br>- Học cách theo dõi tiến trình và trạng thái sao lưu. | 27/10/2026 | 27/10/2026 | [AWS Backup Workshop](https://000013.awsfcaj.com/) |
| 4 | - Tìm hiểu quy trình phục hồi dữ liệu từ các bản sao lưu.<br>- Làm quen với Recovery Point và Restore Job.<br>- Nắm cách kiểm tra tính toàn vẹn bản sao lưu và thiết lập thời gian lưu giữ. | 28/10/2026 | 28/10/2026 | [AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)<br>[AWS Backup Workshop](https://000013.awsfcaj.com/) |
| 5 | - Khám phá AWS WAF và mục tiêu bảo mật ứng dụng.<br>- Nghiên cứu Web ACL cùng các quy tắc lọc truy cập cho ứng dụng web.<br>- Hiểu cách AWS WAF kiểm tra lưu lượng HTTP và HTTPS gửi đến. | 29/10/2026 | 29/10/2026 | [AWS WAF Workshop](https://000026.awsfcaj.com/)<br>[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) |
| 6 | - Tham khảo hướng dẫn cấu hình Web ACL và áp dụng các quy tắc bảo mật.<br>- Phân biệt các hành động xử lý của AWS WAF:<br>&emsp; + Allow.<br>&emsp; + Block.<br>&emsp; + Count.<br>- Tìm hiểu cách giám sát các yêu cầu bị chặn.<br>- Tổng hợp và ghi chú kiến thức trọng tâm trong tuần.<br>- Học Amazon GuardDuty: Bật detector cơ bản của GuardDuty và tìm hiểu ý nghĩa của security finding mà không đi vào điều tra nâng cao. | 30/10/2026 | 30/10/2026 | [AWS WAF Workshop](https://000026.awsfcaj.com/)<br>[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)<br>[Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) |

---

### Kết quả đạt được

- Hiểu rõ AWS Backup giúp tự động hóa việc sao lưu và khôi phục dữ liệu trên AWS.
- Nắm vững các thành phần trọng yếu của AWS Backup:
  - **Backup Vault:** Kho lưu trữ tập trung các bản sao lưu.
  - **Backup Plan:** Chính sách định nghĩa lịch trình và quy tắc sao lưu.
  - **Recovery Point:** Bản sao lưu ghi nhận trạng thái tài nguyên tại một thời điểm cụ thể.
- Thành thạo quy trình lập Backup Plan, lựa chọn tài nguyên và giám sát tác vụ sao lưu theo hướng dẫn.
- Nắm được cách thức khôi phục dữ liệu từ bản sao lưu khi xảy ra sự cố.
- Nhận biết vai trò của AWS WAF trong bảo vệ ứng dụng web bằng cách kiểm tra và sàng lọc yêu cầu truy cập.
- Làm quen với Web ACL cùng ba hành động xử lý cơ bản: Allow, Block và Count.
- Hiểu sâu hơn cách kết hợp sao lưu dữ liệu và kiểm soát lưu lượng web để nâng cao độ an toàn cho hệ thống AWS.
