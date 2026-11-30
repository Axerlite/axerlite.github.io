---
title: "Week 7 Worklog"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Develop the core **AWS Lambda** function for **CostGuard** in Python (`boto3`) to scan running EC2 instances and evaluate runtime thresholds.
* Implement dynamic parameter loading from **SSM Parameter Store** and tag-based filtering to exclude whitelisted instances.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Designed the modular code structure for the Lambda function (`handler.py`, `ssm_config.py`, `ec2_scanner.py`) <br> - Reviewed `boto3` APIs for EC2 (`describe_instances`) and SSM (`get_parameters_by_path`) | 10/26/2026 | 10/26/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/index.html> |
| Tue | - **Development:** Implemented a configuration loader to fetch parameters under `/costguard/` from **SSM Parameter Store** with in-memory caching to minimize API calls | 10/27/2026 | 10/27/2026 | Team Engineering Docs |
| Wed | - **Development:** Built an EC2 scanner module to inspect all `running` instances, extracting `InstanceId`, `LaunchTime`, `InstanceType`, and `Tags` <br> - Implemented tag-filtering logic to skip protected instances (e.g., `AutoStop=false` or `Environment=production`) | 10/28/2026 | 10/29/2026 | Team Engineering Docs |
| Thu | - Integrated the Lambda function with the **DynamoDB** table (`CostGuardSessions`) to compare session start timestamps and calculate active runtime durations | 10/29/2026 | 10/29/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/> |
| Fri | - Packaged and deployed the function to AWS Lambda, running validation tests in `dry-run` mode (logging candidate instances to CloudWatch Logs without stopping them) | 10/30/2026 | 10/30/2026 | AWS CloudWatch Logs |

### Week 7 Achievements:

* Completed the core **AWS Lambda** processing pipeline in Python `boto3`, dynamically loading operational rules from **SSM Parameter Store** without hardcoded values.
* Built a reliable **Tag-based Whitelist Filter**, ensuring critical workloads tagged with `AutoStop=false` remain untouched.
* Validated idle-duration calculations and state lookups against the **DynamoDB** `CostGuardSessions` table using `dry-run` diagnostics in CloudWatch Logs.