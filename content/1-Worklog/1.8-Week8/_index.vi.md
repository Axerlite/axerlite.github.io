---
title: "Worklog Tuần 8"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hoàn thiện tính năng tự động dừng các EC2 instance nhàn rỗi (`ec2:StopInstances`) khi vượt ngưỡng thời gian quy định.
* Cập nhật trạng thái và lịch sử hành động vào bảng **Amazon DynamoDB** (`CostGuardSessions`), đồng thời tối ưu quyền hạn **IAM Execution Role** theo nguyên tắc đặc quyền tối thiểu.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Lập trình:** Bổ sung hàm thực thi `ec2_client.stop_instances()` cho các instance vi phạm ngưỡng thời gian khi tắt chế độ `dry-run` <br> - Xử lý ngoại lệ (`ClientError`) đối với các trường hợp instance đang ở trạng thái chuyển tiếp (`pending`, `stopping`) | 02/11/2026 | 02/11/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2.html> |
| 3 | - **Lập trình:** Viết hàm ghi nhận kết quả thực thi vào bảng **DynamoDB** `CostGuardSessions` (lưu `LastAction`, `StoppedAt`, `IdleDurationMinutes` và ước tính chi phí tiết kiệm được) | 03/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/> |
| 4 | - Rà soát và thu hẹp quyền hạn của **IAM Role** gắn cho Lambda: chỉ cấp phép `ec2:DescribeInstances`, `ec2:StopInstances` (kèm điều kiện Tag), `dynamodb:PutItem`/`UpdateItem`/`GetItem` trên đúng ARN bảng `CostGuardSessions` và `ssm:GetParametersByPath` | 04/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 5 | - **Thực hành:** Khởi tạo 3 EC2 instance thử nghiệm (`t2.micro` / `t3.micro`) với các bộ Tag khác nhau (`AutoStop=true`, `AutoStop=false`, và không gắn Tag) để kiểm tra hành vi của Lambda | 05/11/2026 | 05/11/2026 | AWS Management Console |
| 6 | - Đánh giá kết quả chạy thực tế trên CloudWatch Logs, kiểm tra trạng thái các EC2 instance chuyển sang `stopped` và đối chiếu dữ liệu lưu trong DynamoDB | 06/11/2026 | 06/11/2026 | Nhật ký kiểm thử nhóm |

### Kết quả đạt được tuần 8:

* Hoàn thiện luồng tự động hóa cốt lõi của **CostGuard**: hệ thống tự động phát hiện và dừng chính xác các EC2 instance vượt ngưỡng thời gian nhàn rỗi mà không cần can thiệp thủ công.
* Đảm bảo tính toàn vẹn dữ liệu lịch sử trên **Amazon DynamoDB** (`CostGuardSessions`), ghi vết đầy đủ thời điểm dừng máy và thông số phiên làm việc của từng instance.
* Áp dụng thành công nguyên tắc bảo mật **Least Privilege** cho IAM Execution Role, ngăn chặn rủi ro hàm Lambda tác động nhầm vào các tài nguyên ngoài phạm vi quản lý.