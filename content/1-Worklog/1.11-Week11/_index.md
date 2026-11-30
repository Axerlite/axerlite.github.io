---
title: "Week 11 Worklog"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Author a step-by-step **Hands-on Workshop** guide enabling any user to reproduce and deploy **CostGuard** from scratch.
* Capture annotated AWS Console screenshots for every configuration step and validate the **Clean up resources** procedure to prevent lingering charges.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Outlined the end-to-end **Workshop** structure on the Hugo site (Overview, Prerequisites, Service Deployment, Verification, and Resource Cleanup) | 11/23/2026 | 11/23/2026 | FCAJ Workshop Template |
| Tue | - **Documentation:** Wrote detailed setup instructions for foundational resources (DynamoDB table, SSM Parameter Store, CloudTrail, and SNS Topic) with annotated Console screenshots | 11/24/2026 | 11/24/2026 | Team Engineering Docs |
| Wed | - **Documentation:** Documented IAM Execution Role creation, AWS Lambda deployment (with well-commented Python `boto3` code), and Amazon EventBridge rule configuration | 11/25/2026 | 11/26/2026 | Team Engineering Docs |
| Thu | - Conducted a full walkthrough on a clean AWS account strictly following the written guide to catch missing steps, typos, or UI discrepancies | 11/26/2026 | 11/26/2026 | AWS Management Console |
| Fri | - Authored the **Resource Cleanup** section in dependency order (EventBridge Rules, Lambda, SNS, DynamoDB, SSM Parameters, CloudTrail, and IAM Role) and translated the full Workshop into bilingual English/Vietnamese | 11/27/2026 | 11/27/2026 | Team Engineering Docs |

### Week 11 Achievements:

* Delivered a complete, bilingual (English/Vietnamese) **Hands-on Workshop** guide supported by clear, step-by-step AWS Management Console screenshots.
* Validated reproducibility from scratch on a clean AWS account, ensuring a 100% success rate for readers following the instructions.
* Established a safe **Resource Cleanup** checklist so learners can tear down all provisioned services cleanly with zero residual billing.