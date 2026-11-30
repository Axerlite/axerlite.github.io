---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Conduct comprehensive End-to-End (E2E) testing for **CostGuard** in a live AWS environment.
* Handle operational edge cases, optimize Lambda execution performance, and set up health monitoring via **Amazon CloudWatch**.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Designed a comprehensive E2E test suite covering concurrent EC2 launches, mid-session tag updates, and repeated stop/start cycles within the same day | 11/16/2026 | 11/16/2026 | Team Test Plan |
| Tue | - **Testing & Bug Fixing:** Handled edge cases such as EC2 instances managed by Auto Scaling Groups (preventing stop/relaunch loops) and cold-start records missing from DynamoDB | 11/17/2026 | 11/18/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/> |
| Wed | - Tuned Lambda Memory and Timeout configurations and set up **CloudWatch Alarms** to notify administrators if function errors occur (`Errors > 0`) | 11/18/2026 | 11/18/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-functions.html> |
| Thu | - Ran a continuous 48-hour live soak test with staging EC2 instances, auditing **CloudTrail** logs, **DynamoDB** records, and **SNS** email alerts | 11/19/2026 | 11/20/2026 | AWS Management Console |
| Fri | - Collected system telemetry (average Lambda duration, detection accuracy, and actual billing metrics in AWS Cost Explorer) for final documentation | 11/20/2026 | 11/20/2026 | AWS Cost Explorer |

### Week 10 Achievements:

* Completed end-to-end integration testing with a 100% pass rate across all validation scenarios and zero false-positive shutdowns.
* Resolved edge cases involving EC2 lifecycle transitions, Auto Scaling exclusions, and session state synchronization in **Amazon DynamoDB**.
* Configured proactive operational monitoring via **Amazon CloudWatch**, confirming that Lambda runs well within AWS Free Tier limits with an average execution time under 1 second per scan.