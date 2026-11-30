---
title: "Week 8 Worklog"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Implement automated shutdown logic (`ec2:StopInstances`) for idle EC2 instances exceeding configured runtime thresholds.
* Persist action logs and updated session states into **Amazon DynamoDB** (`CostGuardSessions`), and tighten the **IAM Execution Role** under least-privilege principles.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Development:** Added `ec2_client.stop_instances()` execution logic for threshold-breaching instances when `dry-run` mode is disabled <br> - Implemented `ClientError` exception handling for instances in transitional states (`pending`, `stopping`) | 11/02/2026 | 11/02/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2.html> |
| Tue | - **Development:** Built state-persistence routines to update **DynamoDB** `CostGuardSessions` with `LastAction`, `StoppedAt`, `IdleDurationMinutes`, and estimated cost savings | 11/03/2026 | 11/04/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/> |
| Wed | - Audited and scoped down the Lambda **IAM Execution Role**: restricted permissions strictly to `ec2:DescribeInstances`, tag-conditioned `ec2:StopInstances`, `dynamodb:PutItem`/`UpdateItem`/`GetItem` on the `CostGuardSessions` ARN, and `ssm:GetParametersByPath` | 11/04/2026 | 11/04/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| Thu | - **Practice:** Launched 3 staging EC2 instances (`t2.micro` / `t3.micro`) with distinct tag configurations (`AutoStop=true`, `AutoStop=false`, and untagged) to validate Lambda enforcement behavior | 11/05/2026 | 11/05/2026 | AWS Management Console |
| Fri | - Verified live execution traces in CloudWatch Logs, confirmed target instances transitioned to `stopped`, and cross-checked persisted records in DynamoDB | 11/06/2026 | 11/06/2026 | Team Test Logs |

### Week 8 Achievements:

* Completed the core automation engine of **CostGuard**, accurately detecting and stopping idle EC2 instances without manual intervention.
* Guaranteed reliable audit trails in **Amazon DynamoDB** (`CostGuardSessions`), recording exact shutdown timestamps and session telemetry per instance.
* Enforced **Least-Privilege IAM** boundaries on the Lambda Execution Role, preventing unintended modifications to out-of-scope AWS resources.