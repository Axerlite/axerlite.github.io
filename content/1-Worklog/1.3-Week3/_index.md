---
title: "Week 3 Worklog"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Understand the Serverless computing paradigm on AWS, focusing on **AWS Lambda** and **Amazon EventBridge**.
* Analyze real-world cloud cost optimization challenges and finalize the **CostGuard** project scope with the team.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Studied Serverless design principles and Event-driven Architecture on AWS <br> - Explored AWS Lambda internals (Runtimes, Execution Roles, Cold Starts, Timeouts, Memory allocation) | 09/28/2026 | 09/28/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tue | - **Practice:** Created the first AWS Lambda function using the Python runtime <br> - Attached an IAM Execution Role and inspected execution logs in Amazon CloudWatch Logs | 09/29/2026 | 09/29/2026 | <https://docs.aws.amazon.com/lambda/> |
| Wed | - Studied Amazon EventBridge (Schedule Rules, Event Patterns, Cron/Rate expressions) <br> - **Practice:** Configured a scheduled rule to periodically trigger a Lambda function | 09/30/2026 | 09/30/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| Thu | - Held a team analysis session on cloud waste: developers and students frequently leave EC2 instances running after work or labs <br> - Evaluated existing approaches (AWS Instance Scheduler vs. a lightweight custom serverless solution) | 10/01/2026 | 10/01/2026 | FCAJ Team Discussion |
| Fri | - Finalized the capstone topic **CostGuard** (Serverless AWS Cost Monitoring & Automated EC2 Shutdown System) <br> - Defined the core AWS service stack and distributed research tasks among the 3 team members | 10/02/2026 | 10/02/2026 | FCAJ Team Discussion |

### Week 3 Achievements:

* Gained a clear understanding of Serverless architecture and how **Amazon EventBridge** pairs with **AWS Lambda** to automate recurring operational tasks without maintaining always-on servers.
* Successfully deployed a Python-based Lambda function, configured least-privilege IAM Execution Roles, and verified runtime diagnostics via CloudWatch Logs.
* Completed requirement analysis and officially scoped the **CostGuard** project with the following core goals:
  * Automatically detect running EC2 instances that remain idle or exceed configured runtime thresholds.
  * Enable dynamic threshold and tag-based whitelist configuration via **AWS SSM Parameter Store**.
  * Track session states in **Amazon DynamoDB** and deliver automated email alerts via **Amazon SNS**.
* Aligned on the Week 4 roadmap to finalize the system architecture diagram and draft the Project Proposal.