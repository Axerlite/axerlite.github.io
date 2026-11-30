---
title: "Worklog Tuần 11"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Biên soạn bộ tài liệu hướng dẫn thực hành (**Hands-on Workshop**) chi tiết từng bước để bất kỳ người dùng nào cũng có thể tự triển khai lại hệ thống **CostGuard**.
* Chụp ảnh màn hình minh họa đầy đủ các bước cấu hình và kiểm thử quy trình dọn dẹp tài nguyên (**Clean up resources**) để đảm bảo không phát sinh chi phí tồn đọng.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Lên cấu trúc tổng thể cho bài **Workshop** trên trang báo cáo Hugo (Tổng quan, Chuẩn bị môi trường, Triển khai từng dịch vụ, Kiểm thử kết quả và Dọn dẹp tài nguyên) | 23/11/2026 | 23/11/2026 | Mẫu Workshop FCAJ |
| 3 | - **Biên soạn tài liệu:** Viết hướng dẫn chi tiết phần chuẩn bị hạ tầng (khởi tạo bảng DynamoDB, cấu hình SSM Parameter Store, bật CloudTrail và tạo SNS Topic) kèm ảnh chụp màn hình AWS Console | 24/11/2026 | 24/11/2026 | Tài liệu kỹ thuật nhóm |
| 4 | - **Biên soạn tài liệu:** Viết hướng dẫn tạo IAM Execution Role, deploy hàm AWS Lambda (kèm mã nguồn Python `boto3` đã chú thích rõ ràng) và thiết lập các quy tắc Amazon EventBridge | 25/11/2026 | 26/11/2026 | Tài liệu kỹ thuật nhóm |
| 5 | - Thực hiện diễn tập (Dry-run Workshop) trên một tài khoản AWS trắng hoàn toàn theo đúng từng bước đã viết để rà soát lỗi chính tả, thiếu bước hoặc sai lệch giao diện Console | 26/11/2026 | 26/11/2026 | AWS Management Console |
| 6 | - Viết phần hướng dẫn **Dọn dẹp tài nguyên (Clean up)** theo đúng thứ tự phụ thuộc (xóa EventBridge Rules, Lambda, SNS, DynamoDB, SSM Parameters, CloudTrail và IAM Role) và dịch toàn bộ nội dung Workshop sang song ngữ Anh – Việt | 27/11/2026 | 27/11/2026 | Tài liệu kỹ thuật nhóm |

### Kết quả đạt được tuần 11:

* Hoàn thiện bộ tài liệu hướng dẫn thực hành (**Hands-on Workshop**) song ngữ Anh – Việt trực quan, rõ ràng với đầy đủ hình ảnh minh họa từng thao tác trên AWS Management Console.
* Đã kiểm chứng tính chính xác của toàn bộ tài liệu thông qua việc triển khai lại từ đầu trên một môi trường AWS sạch, đảm bảo tỷ lệ thành công 100% khi làm theo hướng dẫn.
* Xây dựng xong quy trình **Clean up resources** chuẩn xác, giúp người thực hành xóa bỏ hoàn toàn các dịch vụ đã tạo sau khi hoàn tất bài lab mà không để lại chi phí phát sinh ngoài ý muốn.