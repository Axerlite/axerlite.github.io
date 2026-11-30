---
title: "Worklog Tuần 6"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Tìm hiểu và cấu hình **AWS CloudTrail** để theo dõi lịch sử gọi API (`RunInstances`, `StartInstances`, `StopInstances`) trong tài khoản AWS.
* Thiết lập **Amazon EventBridge** để bắt các sự kiện thay đổi trạng thái EC2 theo thời gian thực và kích hoạt hàm Lambda xử lý.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu cơ chế ghi nhật ký quản trị của **AWS CloudTrail** (Management Events, Data Events, Event History và Trail lưu trữ về S3) | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/cloudtrail/> |
| 3 | - **Thực hành:** Khởi tạo một Trail trong AWS CloudTrail kết nối với Amazon S3 bucket <br> - Kiểm tra cấu trúc JSON của sự kiện API khi người dùng khởi tạo hoặc bật EC2 instance | 20/10/2026 | 20/10/2026 | AWS Management Console |
| 4 | - Tìm hiểu cách viết **Event Pattern** trên **Amazon EventBridge** để lọc chính xác sự kiện `EC2 Instance State-change Notification` (`running`, `stopped`, `terminated`) | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 5 | - **Thực hành:** Tạo hai EventBridge Rule cho CostGuard: <br>&emsp; + Rule 1: Bắt sự kiện EC2 chuyển sang trạng thái `running` để ghi nhận mốc thời gian bắt đầu phiên <br>&emsp; + Rule 2: Lịch chạy định kỳ (mỗi 15 phút) để quét toàn bộ các instance đang chạy | 22/10/2026 | 23/10/2026 | AWS Management Console |
| 6 | - Kiểm thử luồng kích hoạt từ EventBridge sang Lambda thử nghiệm, xác nhận payload sự kiện truyền sang đúng định dạng JSON mong muốn | 23/10/2026 | 23/10/2026 | Nhật ký kiểm thử nhóm |

### Kết quả đạt được tuần 6:

* Nắm vững cách thức giám sát và truy vết hoạt động API trên AWS bằng **AWS CloudTrail**, giúp xác định chính xác thời điểm và người dùng khởi tạo các tài nguyên EC2.
* Cấu hình thành công hệ thống bắt sự kiện lai (Hybrid Event-Driven) trên **Amazon EventBridge**, kết hợp giữa việc lắng nghe sự kiện thay đổi trạng thái tức thì và lịch quét định kỳ.
* Đảm bảo mọi hành động bật/tắt EC2 đều được ghi nhận đầy đủ và truyền tải chính xác sang tầng xử lý **AWS Lambda** để chuẩn bị cho bước lập trình logic nghiệp vụ ở Tuần 7.