---
title: "Worklog Week 6"
date: 2026-10-19
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

# Resource Monitoring and Cost Control with Amazon CloudWatch and AWS Budgets

### Weekly Objectives

- Understand the role of Amazon CloudWatch in tracking AWS resource health and activity.
- Gain familiarity with CloudWatch Metrics, Logs, and Alarms.
- Learn how AWS Budgets operates to help manage AWS cloud spending.
- Explore workflows for monitoring system performance and receiving timely alerts.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Study an overview of Amazon CloudWatch and its core monitoring capabilities.<br>- Explore how CloudWatch Metrics collect and track resource data.<br>- Examine EC2 performance indicators such as CPU Utilization and Network Traffic. | 19/10/2026 | 19/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 3 | - Learn how CloudWatch Logs store and display application activity records.<br>- Get hands-on familiarity with CloudWatch Dashboards to visualize metrics in charts.<br>- Walk through tutorials on monitoring EC2 resources via CloudWatch. | 20/10/2026 | 20/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 4 | - Study how CloudWatch Alarms work and how alerts are configured.<br>- Follow tutorials to trigger an alarm when CPU utilization surpasses a chosen threshold.<br>- Examine how CloudWatch delivers notifications once an alarm state is triggered.<br>- Study Amazon SNS: Create a topic and subscription, then send a simple notification when a CloudWatch alarm changes state. | 21/10/2026 | 21/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| 5 | - Explore AWS Budgets for tracking AWS usage expenses.<br>- Distinguish between budget categories such as Cost Budgets and Usage Budgets.<br>- Learn how to define spending limits and configure email notifications. | 22/10/2026 | 22/10/2026 | [AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[AWS Budgets Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 6 | - Walk through the steps to create a budget in AWS Budgets:<br>&emsp;+ Choosing an appropriate budget type.<br>&emsp;+ Specifying a target budget amount.<br>&emsp;+ Defining alert thresholds.<br>&emsp;+ Adding recipient email addresses for notifications.<br>- Study AWS CloudTrail: Review recent account activity and identify which user or service made a recorded API action. | 23/10/2026 | 23/10/2026 | [AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[Creating a Budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)<br>[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |

---

### Learning Outcomes

- Understood how Amazon CloudWatch monitors the operational health of AWS resources and applications.
- Became familiar with the four core CloudWatch features:
  - **Metrics:** Track performance measurements such as CPU utilization and network traffic.
  - **Logs:** Aggregate and inspect system and application log records.
  - **Alarms:** Evaluate metrics and send alerts when configured thresholds are breached.
  - **Dashboards:** Present monitoring metrics visually through graphs and charts.
- Learned how to inspect EC2 performance metrics by following CloudWatch tutorials.
- Recognized how CloudWatch Alarms assist in detecting anomalies requiring attention.
- Understood the purpose of AWS Budgets in monitoring cloud spending and resource consumption.
- Became comfortable with creating budgets, setting alert thresholds, and configuring email notifications.
- Clarified that AWS Budgets provides spending alerts rather than automatically blocking charges once a budget is exceeded.
