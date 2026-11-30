---
title: "Worklog Tuần 5"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Khởi tạo và cấu hình lớp lưu trữ dữ liệu NoSQL bằng **Amazon DynamoDB** để quản lý trạng thái phiên hoạt động của các EC2 instance.
* Thiết lập quản lý cấu hình tập trung bằng **AWS Systems Manager (SSM) Parameter Store** để tách biệt tham số vận hành khỏi mã nguồn.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu mô hình dữ liệu NoSQL của **Amazon DynamoDB** (Partition Key, Sort Key, Capacity Modes: On-Demand vs. Provisioned, TTL) | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 3 | - **Thực hành:** Khởi tạo bảng DynamoDB `CostGuardSessions` với chế độ On-Demand <br> - Cấu hình Partition Key (`InstanceId`) và bật tính năng Time to Live (TTL) để tự động dọn dẹp các bản ghi phiên cũ | 13/10/2026 | 13/10/2026 | AWS Management Console |
| 4 | - Tìm hiểu dịch vụ **AWS Systems Manager (SSM) Parameter Store** (Standard vs. Advanced tier, kiểu dữ liệu String, StringList, SecureString) | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/systems-manager/> |
| 5 | - **Thực hành:** Tạo hệ thống phân cấp tham số cấu hình cho CostGuard trên SSM Parameter Store (ví dụ: `/costguard/idle-threshold-minutes`, `/costguard/excluded-tags`, `/costguard/dry-run-mode`) | 15/10/2026 | 15/10/2026 | AWS Management Console |
| 6 | - Viết script kiểm thử nhỏ bằng Python (`boto3`) tại môi trường local để đọc/ghi dữ liệu vào bảng `CostGuardSessions` và truy xuất tham số từ SSM Parameter Store | 16/10/2026 | 16/10/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/index.html> |

### Kết quả đạt được tuần 5:

* Hoàn tất việc khởi tạo và tối ưu bảng **Amazon DynamoDB** (`CostGuardSessions`), đảm bảo khả năng truy xuất trạng thái từng EC2 instance với độ trễ thấp và tự động xóa dữ liệu hết hạn nhờ TTL.
* Xây dựng xong bộ tham số cấu hình động trên **SSM Parameter Store**, giúp người quản trị dễ dàng thay đổi ngưỡng thời gian chờ hoặc chế độ chạy thử (`dry-run`) mà không cần sửa code hay deploy lại hàm Lambda.
* Kiểm thử thành công việc kết nối và thao tác CRUD giữa Python `boto3` với DynamoDB và SSM Parameter Store thông qua IAM User có quyền hạn tối thiểu.