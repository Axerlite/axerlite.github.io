---
title: "Week 5 Worklog"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Provision and configure a NoSQL data persistence layer using **Amazon DynamoDB** to track EC2 instance session states.
* Set up centralized configuration management via **AWS Systems Manager (SSM) Parameter Store** to decouple operational parameters from application code.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Studied **Amazon DynamoDB** NoSQL data modeling (Partition Keys, Sort Keys, On-Demand vs. Provisioned capacity modes, and TTL) | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| Tue | - **Practice:** Provisioned the `CostGuardSessions` DynamoDB table in On-Demand mode <br> - Configured `InstanceId` as the Partition Key and enabled Time to Live (TTL) to automatically purge expired session records | 10/13/2026 | 10/13/2026 | AWS Management Console |
| Wed | - Explored **AWS Systems Manager (SSM) Parameter Store** (Standard vs. Advanced tiers, String, StringList, and SecureString parameter types) | 10/14/2026 | 10/14/2026 | <https://docs.aws.amazon.com/systems-manager/> |
| Thu | - **Practice:** Created a hierarchical parameter structure for CostGuard in SSM Parameter Store (e.g., `/costguard/idle-threshold-minutes`, `/costguard/excluded-tags`, `/costguard/dry-run-mode`) | 10/15/2026 | 10/15/2026 | AWS Management Console |
| Fri | - Wrote a local Python (`boto3`) validation script to perform read/write operations on `CostGuardSessions` and fetch parameters from SSM Parameter Store | 10/16/2026 | 10/16/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/index.html> |

### Week 5 Achievements:

* Provisioned and configured the **Amazon DynamoDB** table (`CostGuardSessions`), ensuring low-latency state lookups per EC2 instance and automated record expiration via TTL.
* Established a dynamic parameter hierarchy in **SSM Parameter Store**, enabling administrators to adjust idle thresholds or toggle `dry-run` mode on the fly without modifying or redeploying Lambda code.
* Verified programmatic CRUD operations and parameter retrieval using Python `boto3` under a least-privilege IAM policy.