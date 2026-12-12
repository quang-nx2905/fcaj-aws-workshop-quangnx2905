---
title: "Worklog Week 6"
date: 2026-10-19
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

# Monitoring Resources and Managing Costs with Amazon CloudWatch and AWS Budgets — Amazon SNS and AWS CloudTrail

### Weekly Objectives

- Understand how Amazon CloudWatch follows the health and activity of AWS resources.
- Become familiar with CloudWatch Metrics, Logs, and Alarms.
- Learn how AWS Budgets supports control of AWS cloud expenditure.
- Explore ways to monitor performance and receive alerts at the appropriate time.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review Amazon CloudWatch and its main monitoring functions.<br>- Examine how CloudWatch Metrics collect and follow resource measurements.<br>- Inspect EC2 indicators such as CPU Utilization and Network Traffic. | 19/10/2026 | 19/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 3 | - Learn how CloudWatch Logs collect and present application activity records.<br>- Practice using CloudWatch Dashboards to display metrics as charts.<br>- Follow tutorials for monitoring EC2 resources with CloudWatch. | 20/10/2026 | 20/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| 4 | - Learn the operation of CloudWatch Alarms and the process for configuring alerts.<br>- Use tutorials to activate an alarm when CPU utilization exceeds a selected threshold.<br>- Examine how CloudWatch sends notifications after an alarm changes state.<br>- Study Amazon SNS by creating a topic and subscription, then sending a simple notification when a CloudWatch alarm changes state. | 21/10/2026 | 21/10/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| 5 | - Use AWS Budgets to monitor AWS usage costs.<br>- Compare budget types such as Cost Budgets and Usage Budgets.<br>- Learn to set spending limits and enable email alerts. | 22/10/2026 | 22/10/2026 | [AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[AWS Budgets Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 6 | - Practice creating an AWS Budget by:<br>&emsp;+ Selecting a suitable budget type.<br>&emsp;+ Entering a target budget amount.<br>&emsp;+ Setting alert thresholds.<br>&emsp;+ Adding email recipients for notifications.<br>- Study AWS CloudTrail by reviewing recent account activity and identifying the user or service behind a recorded API action. | 23/10/2026 | 23/10/2026 | [AWS Budgets Workshop](https://000007.awsfcaj.com/)<br>[Creating a Budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html)<br>[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |

---

### Learning Outcomes

- Understood how Amazon CloudWatch observes the operating condition of AWS resources and applications.
- Became familiar with four central CloudWatch capabilities:
  - **Metrics:** Record measurements such as CPU utilization and network traffic.
  - **Logs:** Collect and review system and application log entries.
  - **Alarms:** Evaluate metrics and issue alerts when thresholds are exceeded.
  - **Dashboards:** Display monitoring information through graphs and charts.
- Learned to examine EC2 performance measurements through CloudWatch tutorials.
- Recognized that CloudWatch Alarms help identify unusual conditions that need attention.
- Understood how AWS Budgets supports monitoring of cloud expenses and resource usage.
- Practiced creating budgets, defining alert thresholds, and setting up email notifications.
- Clarified that AWS Budgets sends spending alerts but does not automatically stop charges after a budget is exceeded.
