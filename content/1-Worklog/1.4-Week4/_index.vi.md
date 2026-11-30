---
title: "Worklog Tuần 4"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Thiết kế sơ đồ kiến trúc chi tiết và luồng xử lý dữ liệu cho hệ thống **CostGuard**.
* Ước tính chi phí vận hành hạ tầng bằng **AWS Pricing Calculator** và hoàn thiện bản **Đề xuất dự án (Proposal)**.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu các nguyên tắc thiết kế theo khung **AWS Well-Architected Framework** (đặc biệt là trụ cột Cost Optimization và Operational Excellence) <br> - Xác định luồng dữ liệu end-to-end giữa CloudTrail, EventBridge, Lambda, DynamoDB, SSM Parameter Store và SNS | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/wellarchitected/> |
| 3 | - Vẽ sơ đồ kiến trúc hệ thống **CostGuard** bằng công cụ Draw.io với bộ icon AWS chuẩn <br> - Thiết kế cấu trúc bảng DynamoDB (`CostGuardSessions`) gồm Partition Key, Sort Key và các thuộc tính trạng thái phiên | 06/10/2026 | 07/10/2026 | Tài liệu thiết kế nhóm |
| 4 | - Sử dụng **AWS Pricing Calculator** để tính toán chi phí dự kiến hàng tháng cho toàn bộ dịch vụ của dự án <br> - Đối chiếu hạn mức **AWS Free Tier** cho Lambda, DynamoDB, SSM Parameter Store và SNS | 07/10/2026 | 07/10/2026 | <https://calculator.aws/> |
| 5 | - Soạn thảo tài liệu **Project Proposal** (Bối cảnh bài toán, Kiến trúc giải pháp, Bảng phân tích chi phí, Rủi ro và Kế hoạch triển khai 12 tuần) | 08/10/2026 | 09/10/2026 | Mẫu Proposal FCAJ |
| 6 | - Review chéo nội dung Proposal trong nhóm và trình bày bản thiết kế để nhận góp ý từ mentor FCAJ | 09/10/2026 | 09/10/2026 | Thảo luận nhóm FCAJ |

### Kết quả đạt được tuần 4:

* Hoàn thiện sơ đồ kiến trúc chi tiết của **CostGuard**, làm rõ cơ chế phối hợp giữa các dịch vụ serverless và luồng sự kiện tự động phát hiện – ngắt EC2 nhàn rỗi.
* Xây dựng xong bảng dự toán chi phí vận hành trên **AWS Pricing Calculator**, chứng minh hệ thống có chi phí vận hành gần như bằng $0/tháng nhờ tận dụng tối đa gói AWS Free Tier.
* Hoàn tất tài liệu **Project Proposal** song ngữ Anh – Việt, xác định rõ tiêu chí đánh giá thành công (KPIs), các kịch bản kiểm thử và lộ trình phát triển chi tiết cho giai đoạn lập trình từ Tuần 5 đến Tuần 10.