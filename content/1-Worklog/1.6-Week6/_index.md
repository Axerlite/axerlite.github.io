---
title: "Week 6 Worklog"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand and configure **AWS CloudTrail** to audit API calls (`RunInstances`, `StartInstances`, `StopInstances`) across the AWS account.
* Set up **Amazon EventBridge** rules to capture real-time EC2 state changes and trigger Lambda processing workflows.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Studied **AWS CloudTrail** auditing mechanisms (Management Events, Data Events, Event History, and S3 Trail delivery) | 10/19/2026 | 10/19/2026 | <https://docs.aws.amazon.com/cloudtrail/> |
| Tue | - **Practice:** Created a CloudTrail Trail integrated with an Amazon S3 bucket <br> - Inspected raw JSON API event payloads generated when launching or starting EC2 instances | 10/20/2026 | 10/20/2026 | AWS Management Console |
| Wed | - Learned how to craft **Amazon EventBridge Event Patterns** to filter `EC2 Instance State-change Notification` events (`running`, `stopped`, `terminated`) | 10/21/2026 | 10/21/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| Thu | - **Practice:** Configured two EventBridge Rules for CostGuard: <br>&emsp; + Rule 1: Event-driven rule capturing EC2 `running` transitions to record session start timestamps <br>&emsp; + Rule 2: Scheduled rule (every 15 minutes) to periodically audit all active instances | 10/22/2026 | 10/23/2026 | AWS Management Console |
| Fri | - Tested end-to-end event delivery from EventBridge to a staging Lambda function, verifying incoming JSON event structures | 10/23/2026 | 10/23/2026 | Team Test Logs |

### Week 6 Achievements:

* Mastered API activity auditing and resource tracking using **AWS CloudTrail**, enabling accurate identification of when and by whom EC2 instances are launched.
* Built a hybrid event-driven trigger architecture in **Amazon EventBridge**, combining real-time state-change listeners with periodic schedule rules.
* Verified reliable event routing from EC2 state transitions into **AWS Lambda**, establishing the foundation for implementing core business logic in Week 7.