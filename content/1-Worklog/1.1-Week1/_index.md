---
title: "Week 1 Worklog"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Connect and get acquainted with mentors and fellow interns in the First Cloud AI Journey (FCAJ) program.
* Master AWS cloud fundamentals, Identity and Access Management (IAM), and core operations using both the AWS Management Console and AWS CLI.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Attended the orientation session and connected with FCAJ members <br> - Reviewed program guidelines, training roadmap, and internship reporting standards | 09/14/2026 | 09/14/2026 | FCAJ Internal Docs |
| Tue | - Studied AWS Global Infrastructure (Regions, Availability Zones, Edge Locations) <br> - Explored core service categories: Compute, Storage, Networking, and Database | 09/15/2026 | 09/15/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | - Set up an AWS Free Tier account and enabled MFA on the Root account <br> - Learned AWS IAM concepts (Users, Groups, Roles, and Least-Privilege Policies) | 09/16/2026 | 09/16/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | - Installed and configured AWS CLI v2 on the local workstation <br> - **Practice:** Created an IAM User, configured Access/Secret Keys, and verified CLI authentication | 09/17/2026 | 09/17/2026 | <https://docs.aws.amazon.com/cli/> |
| Fri | - Studied Amazon EC2 fundamentals (Instance types, AMIs, Key Pairs, Security Groups) <br> - **Practice:** Launched the first EC2 instance and established a remote SSH connection | 09/18/2026 | 09/18/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 1 Achievements:

* Gained a solid understanding of AWS Global Infrastructure and core cloud service groups (Compute, Storage, Networking, Security).
* Successfully created an AWS account, secured the Root user with MFA, and configured AWS Budgets alerts to prevent unexpected billing charges.
* Understood AWS IAM permission models and provisioned dedicated IAM Users for daily development tasks instead of using Root credentials.
* Installed and configured AWS CLI locally, executing fundamental commands (`aws sts get-caller-identity`, `aws ec2 describe-instances`, `aws s3 ls`) to manage cloud resources alongside the web Console.
* Successfully provisioned and connected via SSH to an Amazon EC2 virtual machine.