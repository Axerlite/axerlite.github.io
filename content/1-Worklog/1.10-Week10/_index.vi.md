---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Thực hiện kiểm thử toàn diện (End-to-End Testing) cho toàn bộ hệ thống **CostGuard** trên môi trường AWS thực tế.
* Xử lý các trường hợp ngoại lệ (Edge Cases), tối ưu thời gian phản hồi của hàm Lambda và thiết lập giám sát vận hành qua **Amazon CloudWatch**.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xây dựng bộ kịch bản kiểm thử (Test Cases) bao phủ các tình huống thực tế: bật/tắt nhiều EC2 cùng lúc, đổi Tag giữa chừng, tắt/bật lại máy trong cùng một ngày | 16/11/2026 | 16/11/2026 | Tài liệu kiểm thử nhóm |
| 3 | - **Kiểm thử & Sửa lỗi:** Xử lý các trường hợp ngoại lệ (Edge Cases) như EC2 thuộc Auto Scaling Group (tránh tắt nhầm gây khởi tạo lại liên tục), hoặc instance thiếu dữ liệu trong DynamoDB khi vừa bật | 17/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/> |
| 4 | - Tinh chỉnh cấu hình bộ nhớ (Memory), thời gian chờ (Timeout) cho hàm Lambda và thiết lập **CloudWatch Alarms** cảnh báo nếu hàm thực thi gặp lỗi (`Errors > 0`) | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-functions.html> |
| 5 | - Vận hành thử nghiệm hệ thống liên tục trong 48 giờ với các EC2 mẫu, theo dõi nhật ký **CloudTrail**, bảng **DynamoDB** và email cảnh báo từ **SNS** | 19/11/2026 | 20/11/2026 | AWS Management Console |
| 6 | - Tổng hợp số liệu đo lường (thời gian chạy trung bình của Lambda, độ chính xác phát hiện, chi phí phát sinh thực tế trên AWS Cost Explorer) để đưa vào báo cáo | 20/11/2026 | 20/11/2026 | AWS Cost Explorer |

### Kết quả đạt được tuần 10:

* Hoàn tất quá trình kiểm thử tích hợp end-to-end với 100% kịch bản vượt qua tiêu chuẩn vận hành ổn định, không xảy ra lỗi dừng nhầm tài nguyên quan trọng.
* Xử lý triệt để các trường hợp ngoại lệ liên quan đến vòng đời trạng thái EC2 và đồng bộ dữ liệu phiên trên **Amazon DynamoDB**.
* Thiết lập thành công hệ thống giám sát sức khỏe (Health Monitoring) qua **Amazon CloudWatch**, đảm bảo hàm Lambda luôn hoạt động dưới ngưỡng Free Tier với thời gian thực thi trung bình dưới 1 giây mỗi lần quét.