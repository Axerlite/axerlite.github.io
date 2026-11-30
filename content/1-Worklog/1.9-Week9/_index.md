---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Integrate **Amazon Simple Notification Service (SNS)** into **CostGuard** to deliver automated email notifications to administrators.
* Implement a two-stage alerting mechanism (pre-shutdown warning and post-shutdown summary) to prevent unexpected workflow interruptions.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Studied **Amazon SNS** fundamentals (Topics, Subscriptions, Message Attributes, and Delivery Retry Policies) | 11/09/2026 | 11/09/2026 | <https://docs.aws.amazon.com/sns/> |
| Tue | - **Practice:** Created an SNS Topic (`CostGuardAlertsTopic`) and configured Email Subscriptions <br> - Updated the Lambda IAM Execution Role to grant `sns:Publish` permission scoped to the Topic ARN | 11/10/2026 | 11/10/2026 | AWS Management Console |
| Wed | - **Development:** Implemented the `notifier.py` module in Lambda using `sns_client.publish()` <br> - Structured clear notification templates detailing `InstanceId`, `InstanceType`, `Region`, idle duration, and estimated savings | 11/11/2026 | 11/12/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sns.html> |
| Thu | - Added a pre-shutdown warning trigger at 80% of the idle threshold, giving users time to extend their session or apply a whitelist tag if still active | 11/12/2026 | 11/12/2026 | Team Engineering Docs |
| Fri | - Executed end-to-end notification tests on live instances, verifying email formatting and ensuring duplicate alerts are suppressed within the same session | 11/13/2026 | 11/13/2026 | Team Test Logs |

### Week 9 Achievements:

* Integrated **Amazon SNS** into the **CostGuard** automation pipeline, providing real-time visibility and auditability whenever instances are flagged or stopped.
* Delivered a two-stage notification workflow (pre-shutdown warning and post-shutdown confirmation), balancing aggressive cost savings with developer productivity.
* Tracked alert states in **DynamoDB** (`WarningSent` flag) to prevent duplicate email notifications across recurring EventBridge scans.