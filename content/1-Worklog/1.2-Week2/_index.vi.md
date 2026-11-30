---
title: "Worklog Tuần 2"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Nắm vững kiến trúc mạng ảo Amazon VPC (Subnet, Route Table, Internet Gateway, NAT Gateway, Security Group và NACL).
* Tìm hiểu chuyên sâu các dịch vụ lưu trữ (Amazon EBS, Amazon S3) và cơ chế gắn nhãn tài nguyên (Resource Tagging) phục vụ quản lý chi phí.
* Thành lập nhóm thực tập 3 thành viên và bắt đầu khảo sát ý tưởng dự án.

### Các công việc đã triển khai trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc mạng Amazon VPC (Public/Private Subnet, CIDR Block, Route Table) <br> - Phân biệt cơ chế kiểm soát truy cập của Security Group (Stateful) và Network ACL (Stateless) | 21/09/2026 | 21/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Thực hành:** Tự thiết kế và khởi tạo một Custom VPC hoàn chỉnh <br> - Cấu hình Internet Gateway, NAT Gateway và triển khai EC2 trong cả Public và Private Subnet | 22/09/2026 | 22/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu các giải pháp lưu trữ trên AWS: Amazon EBS (Snapshot, Volume types) và Amazon S3 (Bucket, Storage Classes, Versioning, Lifecycle Policy) <br> - **Thực hành:** Gắn thêm EBS volume vào EC2, tạo S3 bucket và cấu hình quyền truy cập qua Bucket Policy | 23/09/2026 | 24/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu công cụ quản lý chi phí AWS Cost Explorer, AWS Budgets và chiến lược gắn nhãn (Resource Tagging) <br> - Khảo sát nguyên nhân gây lãng phí tài nguyên đám mây phổ biến trên EC2 | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/awsaccountbilling/> |
| 6 | - Họp nhóm 3 thành viên để thống nhất quy trình làm việc, phân chia vai trò và thảo luận các đề tài thực tập tiềm năng | 25/09/2026 | 25/09/2026 | Thảo luận nhóm FCAJ |

### Kết quả đạt được tuần 2:

* Hiểu rõ cách thiết kế hạ tầng mạng an toàn trên Amazon VPC, biết cách cô lập tài nguyên trong Private Subnet và định tuyến lưu lượng qua Internet Gateway / NAT Gateway.
* Thành thạo các thao tác quản lý lưu trữ khối (EBS) và lưu trữ đối tượng (S3), bao gồm tạo Snapshot sao lưu dữ liệu và thiết lập vòng đời lưu trữ (Lifecycle Rules) để tiết kiệm chi phí.
* Nắm được tầm quan trọng của việc gắn Tag chuẩn hóa (`Environment`, `Owner`, `AutoStop`) cho các tài nguyên AWS để phục vụ tự động hóa và theo dõi ngân sách.
* Hoàn tất việc thành lập nhóm dự án 3 thành viên và xác định được hướng đi ban đầu cho bài toán giám sát chi phí và tối ưu vận hành EC2.