---
title: "Week 4 Worklog"
date: 2026-11-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Design the detailed system architecture diagram and end-to-end data flow for **CostGuard**.
* Estimate monthly infrastructure costs using **AWS Pricing Calculator** and finalize the **Project Proposal**.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Studied the **AWS Well-Architected Framework** (focusing on Cost Optimization and Operational Excellence pillars) <br> - Mapped out the end-to-end workflow across CloudTrail, EventBridge, Lambda, DynamoDB, SSM Parameter Store, and SNS | 10/05/2026 | 10/05/2026 | <https://docs.aws.amazon.com/wellarchitected/> |
| Tue | - Created the **CostGuard** architecture diagram in Draw.io using official AWS architecture icons <br> - Designed the Amazon DynamoDB table schema (`CostGuardSessions`) with Partition Key, Sort Key, and session metadata attributes | 10/06/2026 | 10/07/2026 | Team Design Docs |
| Wed | - Used **AWS Pricing Calculator** to estimate monthly operational expenses across all project services <br> - Verified **AWS Free Tier** limits for Lambda, DynamoDB, SSM Parameter Store, and SNS | 10/07/2026 | 10/07/2026 | <https://calculator.aws/> |
| Thu | - Drafted the **Project Proposal** (Problem Statement, Solution Architecture, Cost Estimation, Risk Mitigation, and 12-week Roadmap) | 10/08/2026 | 10/09/2026 | FCAJ Proposal Template |
| Fri | - Conducted a peer review of the Proposal within the team and presented the architecture to FCAJ mentors for feedback | 10/09/2026 | 10/09/2026 | FCAJ Team Discussion |

### Week 4 Achievements:

* Finalized the detailed **CostGuard** system architecture diagram, clearly defining serverless service interactions and automated idle-EC2 detection/shutdown workflows.
* Completed a monthly cost projection via **AWS Pricing Calculator**, demonstrating near-zero operational overhead ($0/month) by leveraging AWS Free Tier allocations.
* Delivered the bilingual (English/Vietnamese) **Project Proposal**, establishing clear success metrics (KPIs), validation scenarios, and an implementation roadmap for Weeks 5 through 10.