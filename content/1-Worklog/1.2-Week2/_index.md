---
title: "Week 2 Worklog"
date: 2026-11-30
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Master Amazon VPC networking architecture (Subnets, Route Tables, Internet Gateway, NAT Gateway, Security Groups, and NACLs).
* Deep dive into AWS storage services (Amazon EBS, Amazon S3) and Resource Tagging strategies for cost governance.
* Form a 3-member internship project team and begin exploring project ideas.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Studied Amazon VPC networking concepts (Public/Private Subnets, CIDR Blocks, Route Tables) <br> - Compared stateful Security Groups vs. stateless Network ACLs | 09/21/2026 | 09/21/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Tue | - **Practice:** Designed and provisioned a custom Amazon VPC from scratch <br> - Configured Internet Gateway, NAT Gateway, and deployed EC2 instances across Public and Private Subnets | 09/22/2026 | 09/22/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | - Explored AWS storage options: Amazon EBS (Snapshots, Volume types) and Amazon S3 (Buckets, Storage Classes, Versioning, Lifecycle Policies) <br> - **Practice:** Attached an extra EBS volume to EC2, created an S3 bucket, and configured Bucket Policies | 09/23/2026 | 09/24/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | - Studied AWS Cost Explorer, AWS Budgets, and Resource Tagging best practices <br> - Investigated common cloud resource waste patterns on idle EC2 instances | 09/24/2026 | 09/24/2026 | <https://docs.aws.amazon.com/awsaccountbilling/> |
| Fri | - Held a kickoff meeting with the 3-member project team to align workflows, assign roles, and brainstorm potential capstone topics | 09/25/2026 | 09/25/2026 | FCAJ Team Discussion |

### Week 2 Achievements:

* Gained hands-on proficiency in designing secure network topologies with Amazon VPC, isolating workloads in Private Subnets, and managing traffic routing via IGW and NAT Gateway.
* Mastered block storage (EBS) and object storage (S3) operations, including creating EBS Snapshots for backup and configuring S3 Lifecycle Policies for cost optimization.
* Understood how standardized Resource Tagging (`Environment`, `Owner`, `AutoStop`) enables automated governance and granular cost tracking.
* Finalized the 3-member project team and identified the initial problem space around automated EC2 cost monitoring and idle-resource shutdown.