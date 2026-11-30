---
title: "Worklog Tuần 3"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm hiểu mô hình điện toán Serverless trên AWS với trọng tâm là **AWS Lambda** và **Amazon EventBridge**.
* Phân tích bài toán lãng phí chi phí hạ tầng đám mây thực tế và chốt phạm vi dự án **CostGuard** cùng nhóm thực tập.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tư duy thiết kế Serverless và mô hình Event-driven Architecture trên AWS <br> - Nghiên cứu cơ chế hoạt động của AWS Lambda (Runtime, Execution Role, Cold Start, Timeout, Memory) | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** Tạo hàm AWS Lambda đầu tiên với Python runtime <br> - Gắn IAM Execution Role và kiểm tra nhật ký thực thi trên Amazon CloudWatch Logs | 29/09/2026 | 29/09/2026 | <https://docs.aws.amazon.com/lambda/> |
| 4 | - Tìm hiểu Amazon EventBridge (Schedule Rules, Event Patterns, Cron/Rate expressions) <br> - **Thực hành:** Thiết lập lịch chạy tự động (Scheduled Event) để kích hoạt hàm Lambda theo chu kỳ | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 5 | - Họp nhóm phân tích bài toán thực tế: lập trình viên/sinh viên thường quên tắt các EC2 instance sau giờ làm việc hoặc thực hành <br> - So sánh các giải pháp hiện có (AWS Instance Scheduler vs. giải pháp tự xây dựng gọn nhẹ) | 01/10/2026 | 01/10/2026 | Thảo luận nhóm FCAJ |
| 6 | - Chốt tên đề tài **CostGuard** (Hệ thống giám sát chi phí AWS serverless và tự động tắt EC2) <br> - Xác định danh sách dịch vụ cốt lõi và phân chia nhiệm vụ nghiên cứu cho từng thành viên | 02/10/2026 | 02/10/2026 | Thảo luận nhóm FCAJ |

### Kết quả đạt được tuần 3:

* Nắm vững nguyên lý hoạt động của kiến trúc Serverless và cách kết hợp **Amazon EventBridge** với **AWS Lambda** để tự động hóa các tác vụ vận hành định kỳ mà không cần duy trì máy chủ chạy 24/7.
* Thực hành thành công việc khởi tạo hàm Lambda bằng Python, cấu hình quyền truy cập qua IAM Role và theo dõi log debug trên CloudWatch Logs.
* Hoàn tất bước phân tích yêu cầu nghiệp vụ và chốt đề tài **CostGuard** với các mục tiêu chính:
  * Tự động phát hiện các EC2 instance đang chạy nhưng không hoạt động hoặc vượt ngưỡng thời gian quy định.
  * Cho phép cấu hình linh hoạt ngưỡng thời gian và danh sách ngoại lệ thông qua **SSM Parameter Store** và **Tag**.
  * Lưu vết lịch sử phiên hoạt động vào **DynamoDB** và gửi cảnh báo qua email bằng **Amazon SNS**.
* Thống nhất kế hoạch làm việc tuần tiếp theo để hoàn thiện sơ đồ kiến trúc và tài liệu Đề xuất dự án (Proposal).