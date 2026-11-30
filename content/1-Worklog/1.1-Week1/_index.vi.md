---
title: "Worklog Tuần 1"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Kết nối, làm quen với các mentor và thành viên trong chương trình First Cloud AI Journey (FCAJ).
* Nắm vững kiến thức nền tảng về điện toán đám mây AWS, quản lý định danh IAM và cách thao tác trên AWS Management Console cũng như AWS CLI.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tham gia buổi định hướng, làm quen với các thành viên FCAJ <br> - Tìm hiểu nội quy, lộ trình đào tạo và quy chuẩn báo cáo thực tập | 14/09/2026 | 14/09/2026 | Tài liệu nội bộ FCAJ |
| 3 | - Tìm hiểu tổng quan hạ tầng toàn cầu của AWS (Region, Availability Zone, Edge Location) <br> - Phân loại các nhóm dịch vụ cốt lõi: Compute, Storage, Networking, Database | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Khởi tạo tài khoản AWS Free Tier và thiết lập bảo mật MFA cho tài khoản Root <br> - Tìm hiểu dịch vụ AWS IAM (User, Group, Role, Policy theo nguyên tắc đặc quyền tối thiểu) | 16/09/2026 | 16/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Cài đặt và cấu hình AWS CLI v2 trên môi trường làm việc cá nhân <br> - **Thực hành:** Tạo IAM User, cấu hình Access Key, Secret Key và kiểm tra kết nối qua terminal | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/cli/> |
| 6 | - Tìm hiểu kiến thức cơ bản về Amazon EC2 (Instance types, AMI, Key Pair, Security Group) <br> - **Thực hành:** Khởi chạy EC2 instance đầu tiên và kết nối từ xa qua SSH | 18/09/2026 | 18/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 1:

* Nắm rõ kiến trúc hạ tầng toàn cầu của AWS và chức năng của các nhóm dịch vụ nền tảng (Compute, Storage, Networking, Security).
* Khởi tạo thành công tài khoản AWS, kích hoạt xác thực đa yếu tố (MFA) và thiết lập cảnh báo ngân sách (AWS Budgets) để kiểm soát chi phí ngay từ đầu.
* Hiểu rõ cơ chế phân quyền của AWS IAM và tạo được IAM User phục vụ cho việc lập trình, tránh sử dụng tài khoản Root.
* Cài đặt và cấu hình thành công AWS CLI trên máy tính cá nhân, thực hiện thành thạo các câu lệnh cơ bản (`aws sts get-caller-identity`, `aws ec2 describe-instances`, `aws s3 ls`) để quản lý tài nguyên song song với giao diện web Console.
* Khởi tạo và kết nối SSH thành công vào máy chủ ảo Amazon EC2.