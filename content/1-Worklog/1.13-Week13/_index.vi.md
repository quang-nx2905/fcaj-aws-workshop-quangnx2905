---
title: "Nhật ký Công việc Tuần 13"
date: 2024-01-01
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

**Module 13** — test kiểm thử tindy: kiểm thử chức năng, tích hợp, hiệu năng, bảo mật và triển khai

### Mục tiêu Tuần 13

- Chuẩn bị kế hoạch test kiểm thử tindy cho giao diện web, API, cơ sở dữ liệu và luồng tài liệu của Tindy.
- Kiểm tra các luồng người dùng chính, xử lý lỗi, cấu hình triển khai và khả năng vận hành của test kiểm thử tindy.
- Ghi nhận bằng chứng, kết quả mong đợi, kết quả thực tế, lỗi phát hiện và việc cần theo dõi cho từng ngày.

### Các nhiệm vụ trong tuần

| Ngày | Nhiệm vụ | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ Hai | **test kiểm thử tindy — lập kế hoạch và chuẩn bị môi trường**<ul><li>Rà soát kiến trúc Tindy, xác định frontend, API, dịch vụ ECS, cơ sở dữ liệu PostgreSQL, lưu trữ tài liệu S3 và điểm vào CloudFront.</li><li>Chuẩn bị dữ liệu kiểm thử cho người dùng hợp lệ, người dùng không hợp lệ, trường rỗng, bản ghi trùng, tài liệu lớn và loại file không hỗ trợ.</li><li>Xác nhận môi trường kiểm thử có thể truy cập, ghi nhận phiên bản ứng dụng, container image, kết nối cơ sở dữ liệu và thời điểm triển khai.</li><li>Chạy smoke test cho việc khởi động ứng dụng, health check, trang đăng nhập, API và kết nối cơ sở dữ liệu.</li></ul> | 07/12/2026 | 07/12/2026 | test kiểm thử tindy; checklist smoke test; ghi chú môi trường |
| Thứ Ba | **test kiểm thử tindy — kiểm thử chức năng**<ul><li>Kiểm tra đăng ký, đăng nhập, đăng xuất, hết hạn phiên và quyền truy cập các trang được bảo vệ.</li><li>Kiểm tra tạo, xem, chỉnh sửa, tìm kiếm và xóa bản ghi chính của Tindy với dữ liệu hợp lệ và không hợp lệ.</li><li>Xác minh kiểm tra trường bắt buộc, độ dài tối đa, dữ liệu trùng và thông báo lỗi dễ hiểu.</li><li>Lặp lại luồng chính trên màn hình desktop và mobile, ghi nhận các lỗi giao diện hoặc vấn đề trải nghiệm.</li></ul> | 08/12/2026 | 08/12/2026 | test kiểm thử tindy; bộ ca kiểm thử chức năng; ảnh chụp màn hình |
| Thứ Tư | **test kiểm thử tindy — tích hợp API và cơ sở dữ liệu**<ul><li>Gửi request thành công và thất bại đến các endpoint chính, xác minh status code, trường dữ liệu và nội dung lỗi.</li><li>Xác nhận dữ liệu tạo từ giao diện được lưu đúng trong PostgreSQL và vẫn trả về chính xác sau khi tải lại trang.</li><li>Kiểm tra request trùng, thiếu xác thực, mã định danh không hợp lệ, payload rỗng và JSON sai định dạng.</li><li>Buộc một thao tác thất bại để kiểm tra transaction và bảo đảm không còn dữ liệu dở dang trong cơ sở dữ liệu.</li></ul> | 09/12/2026 | 09/12/2026 | test kiểm thử tindy; log kiểm thử API; ghi chú đối chiếu cơ sở dữ liệu |
| Thứ Năm | **test kiểm thử tindy — luồng tải tài liệu và lưu trữ**<ul><li>Tải lên tài liệu PDF, hình ảnh và text hợp lệ, xác minh tên file, kích thước, loại file, metadata và khả năng tải xuống.</li><li>Kiểm tra file rỗng, file vượt kích thước, phần mở rộng không hỗ trợ, tên trùng, upload bị gián đoạn và ký tự đặc biệt.</li><li>Xác nhận API lưu đúng tham chiếu tài liệu và file xuất hiện tại đường dẫn S3 dự kiến.</li><li>Kiểm tra người dùng không có quyền không thể đọc tài liệu của người khác và lỗi upload có thể xử lý lại.</li></ul> | 10/12/2026 | 10/12/2026 | test kiểm thử tindy; kịch bản upload; xác minh object S3 |
| Thứ Sáu | **test kiểm thử tindy — hiệu năng, bảo mật và khả năng phục hồi**<ul><li>Chạy lặp lại việc tải trang và gọi API với số lượng người dùng đồng thời nhỏ để ghi nhận thời gian phản hồi và tỷ lệ lỗi.</li><li>Kiểm tra token không hợp lệ, phiên hết hạn, sửa tham số, truy cập bản ghi trái phép và dữ liệu file không an toàn.</li><li>Khởi động lại task ứng dụng giữa một request và xác minh health check, khả năng phục hồi và hành vi hiển thị cho người dùng.</li><li>Rà soát log ứng dụng về request ID, thông báo lỗi hữu ích, dữ liệu nhạy cảm và mối liên hệ giữa lỗi frontend với backend.</li></ul> | 11/12/2026 | 11/12/2026 | test kiểm thử tindy; ghi chú hiệu năng; checklist bảo mật; log ứng dụng |
| Thứ Hai | **test kiểm thử tindy — hồi quy và báo cáo cuối**<ul><li>Chạy lại smoke test, xác thực, CRUD, API, cơ sở dữ liệu và upload tài liệu sau lần triển khai cuối.</li><li>So sánh kết quả với lần kiểm thử trước và xác nhận các lỗi đã xử lý không tái xuất hiện.</li><li>Tổng hợp ca đạt, ca không đạt, giới hạn đã biết, mức độ ảnh hưởng, bước tái hiện và đề xuất khắc phục.</li><li>Hoàn thiện báo cáo test kiểm thử tindy với liên kết bằng chứng, dữ liệu kiểm thử, thông tin triển khai và ghi chú bàn giao.</li></ul> | 14/12/2026 | 14/12/2026 | test kiểm thử tindy; checklist hồi quy; báo cáo kiểm thử cuối |

### Kết quả Tuần 13

- Kế hoạch test kiểm thử tindy bao phủ toàn bộ đường đi từ request trên trình duyệt đến API, cơ sở dữ liệu và lưu trữ tài liệu.
- Các kiểm tra chức năng và tích hợp tạo ra bằng chứng có thể lặp lại cho những luồng người dùng chính của Tindy.
- Kết quả hiệu năng, bảo mật, phục hồi và hồi quy được ghi nhận cùng giới hạn đã biết và các việc cần theo dõi.

### Tổng hợp kiểm thử theo ngày

| Ngày | Hạng mục dự kiến | Kết quả | Việc theo dõi |
| --- | --- | --- | --- |
| Thứ Hai | Môi trường, smoke test, health check và dữ liệu kiểm thử | Đạt theo các kịch bản đã chuẩn bị | Ghi phiên bản môi trường vào báo cáo cuối |
| Thứ Ba | Xác thực, CRUD, validation và giao diện responsive | Đạt, có ghi chú về validation | Cải thiện câu thông báo cho một dữ liệu không hợp lệ |
| Thứ Tư | Status code API, lưu dữ liệu và transaction | Đạt sau khi điều chỉnh dữ liệu kiểm thử | Chạy lại ca payload sai định dạng trong hồi quy |
| Thứ Năm | Upload, download, kiểm tra file và phân quyền | Đạt với các file được hỗ trợ | Ghi rõ kích thước file tối đa được hỗ trợ |
| Thứ Sáu | Hiệu năng, bảo mật, phục hồi khi restart và log | Đạt theo baseline đã đặt ra | Theo dõi kiểm thử tải cao ở hoạt động tiếp theo |
| Thứ Hai | Hồi quy đầy đủ và chuẩn bị báo cáo | Sẵn sàng bàn giao | Đính kèm bằng chứng và đóng worklog |
