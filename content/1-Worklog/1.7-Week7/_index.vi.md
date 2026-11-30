---
title: "Worklog Tuần 7"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Lập trình hàm **AWS Lambda** cốt lõi của **CostGuard** bằng Python (`boto3`) để quét danh sách EC2 instance đang chạy và kiểm tra ngưỡng thời gian hoạt động.
* Thiết lập cơ chế đọc tham số động từ **SSM Parameter Store** và lọc bỏ các instance nằm trong danh sách ngoại lệ (Whitelist Tags).

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thiết kế cấu trúc mã nguồn module cho hàm Lambda (`handler.py`, `ssm_config.py`, `ec2_scanner.py`) <br> - Nghiên cứu các API của `boto3` cho EC2 (`describe_instances`) và SSM (`get_parameters_by_path`) | 26/10/2026 | 26/10/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/index.html> |
| 3 | - **Lập trình:** Viết module đọc toàn bộ tham số cấu hình từ **SSM Parameter Store** theo đường dẫn `/costguard/` và lưu cache trong bộ nhớ hàm Lambda để tối ưu số lần gọi API | 27/10/2026 | 27/10/2026 | Tài liệu kỹ thuật nhóm |
| 4 | - **Lập trình:** Viết hàm quét toàn bộ các EC2 instance ở trạng thái `running`, trích xuất `InstanceId`, `LaunchTime`, `InstanceType` và danh sách `Tags` <br> - Xây dựng bộ lọc loại trừ các instance có gắn nhãn miễn trừ (ví dụ: `AutoStop=false` hoặc `Environment=production`) | 28/10/2026 | 29/10/2026 | Tài liệu kỹ thuật nhóm |
| 5 | - Tích hợp hàm Lambda với bảng **DynamoDB** (`CostGuardSessions`) để đối chiếu thời gian bắt đầu phiên và tính toán tổng thời gian hoạt động thực tế của từng instance | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/> |
| 6 | - Đóng gói mã nguồn, deploy lên AWS Lambda và chạy kiểm thử ở chế độ `dry-run` (chỉ ghi log phát hiện ra CloudWatch Logs mà chưa thực thi lệnh tắt máy) | 30/10/2026 | 30/10/2026 | AWS CloudWatch Logs |

### Kết quả đạt được tuần 7:

* Hoàn thiện phần khung xử lý cốt lõi của hàm **AWS Lambda** bằng Python `boto3`, có khả năng tự động đồng bộ tham số cấu hình từ **SSM Parameter Store** mà không cần hardcode trong mã nguồn.
* Xây dựng thành công bộ lọc thông minh theo **Resource Tags**, đảm bảo các máy chủ quan trọng (`AutoStop=false`) không bị ảnh hưởng