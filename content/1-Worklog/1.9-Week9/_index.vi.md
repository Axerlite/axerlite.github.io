---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tích hợp dịch vụ **Amazon Simple Notification Service (SNS)** vào **CostGuard** để gửi email thông báo tự động cho quản trị viên.
* Thiết kế cơ chế cảnh báo hai giai đoạn (cảnh báo trước khi tắt và báo cáo chi tiết sau khi ngắt tài nguyên) để tránh gián đoạn công việc đột ngột.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cơ chế hoạt động của **Amazon SNS** (Topic, Subscription, Message Attributes, Delivery Retry Policies) | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/sns/> |
| 3 | - **Thực hành:** Khởi tạo SNS Topic (`CostGuardAlertsTopic`) và đăng ký địa chỉ email nhận thông báo (Email Subscription) <br> - Cập nhật IAM Execution Role của Lambda để bổ sung quyền `sns:Publish` trên Topic vừa tạo | 10/11/2026 | 10/11/2026 | AWS Management Console |
| 4 | - **Lập trình:** Xây dựng module `notifier.py` trong Lambda sử dụng `sns_client.publish()` <br> - Thiết kế nội dung email trực quan gồm: `InstanceId`, `InstanceType`, `Region`, thời gian chạy nhàn rỗi và ước tính chi phí tiết kiệm | 11/11/2026 | 12/11/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sns.html> |
| 5 | - Bổ sung cơ chế cảnh báo sớm (Pre-shutdown Warning) khi instance đạt 80% ngưỡng thời gian cho phép, giúp người dùng kịp thời gia hạn hoặc gắn thẻ miễn trừ nếu vẫn đang sử dụng | 12/11/2026 | 12/11/2026 | Tài liệu kỹ thuật nhóm |
| 6 | - Kiểm thử toàn bộ luồng gửi thông báo trên môi trường thực tế, kiểm tra định dạng email nhận được và đảm bảo không gửi trùng lặp thông báo trong cùng một phiên | 13/11/2026 | 13/11/2026 | Nhật ký kiểm thử nhóm |

### Kết quả đạt được tuần 9:

* Tích hợp thành công **Amazon SNS** vào quy trình tự động hóa của **CostGuard**, đảm bảo mọi hành động can thiệp vào hạ tầng đều được thông báo minh bạch qua email theo thời gian thực.
* Hoàn thiện cơ chế cảnh báo 2 bước (nhắc nhở trước khi tắt và xác nhận sau khi tắt), cân bằng tốt giữa mục tiêu tiết kiệm chi phí và trải nghiệm vận hành của lập trình viên.
* Kiểm soát thành công trạng thái đã gửi cảnh báo trên **DynamoDB** (`WarningSent` flag), loại bỏ hoàn toàn tình trạng spam email qua các chu kỳ quét của EventBridge.