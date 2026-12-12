---
title: "Worklog Week 7"
date: 2026-10-26
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

# Data Backup and Web Application Security on AWS

### Weekly Objectives

- Understand how AWS Backup centralizes and automates data backups on AWS.
- Become familiar with Backup Vaults, Backup Plans, and data restoration workflows.
- Learn about AWS WAF and how it defends web applications against unwanted traffic.
- Practice managing backup policies and controlling incoming web application requests.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Study the purpose and capabilities of AWS Backup.<br>- Learn the concepts of Backup Vaults, Backup Plans, and Recovery Points.<br>- Survey supported AWS resources such as EC2, EBS, and RDS.<br>- Study AWS Key Management Service (KMS): Learn how a KMS key can encrypt backup data and review the basic permissions needed to use the key. | 26/10/2026 | 26/10/2026 | [AWS Backup Workshop](https://000013.awsfcaj.com/)<br>[AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)<br>[AWS Key Management Service (KMS)](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | - Follow AWS Backup tutorials covering:<br>&emsp;+ Creating a Backup Vault.<br>&emsp;+ Defining a Backup Plan.<br>&emsp;+ Assigning target resources for backup.<br>&emsp;+ Scheduling automated backups.<br>- Learn how to monitor backup job execution status. | 27/10/2026 | 27/10/2026 | [AWS Backup Workshop](https://000013.awsfcaj.com/) |
| 4 | - Study the workflow for restoring data from existing backups.<br>- Gain familiarity with Recovery Points and Restore Jobs.<br>- Learn how to verify backups and configure retention lifecycles. | 28/10/2026 | 28/10/2026 | [AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)<br>[AWS Backup Workshop](https://000013.awsfcaj.com/) |
| 5 | - Explore AWS WAF and its role in application-layer security.<br>- Study Web ACLs and rule sets designed to protect web applications.<br>- Understand how AWS WAF inspects incoming HTTP and HTTPS traffic. | 29/10/2026 | 29/10/2026 | [AWS WAF Workshop](https://000026.awsfcaj.com/)<br>[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) |
| 6 | - Walk through creating Web ACLs and applying security rules.<br>- Examine AWS WAF rule actions:<br>&emsp;+ Allow.<br>&emsp;+ Block.<br>&emsp;+ Count.<br>- Learn how to monitor blocked web requests.<br>- Document and summarize the week's key learnings.<br>- Study Amazon GuardDuty: Enable a basic GuardDuty detector and review the purpose of security findings without performing advanced investigation. | 30/10/2026 | 30/10/2026 | [AWS WAF Workshop](https://000026.awsfcaj.com/)<br>[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)<br>[Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) |

---

### Learning Outcomes

- Understood that AWS Backup provides centralized management for backing up and restoring data on AWS.
- Became familiar with the core components of AWS Backup:
  - **Backup Vault:** A dedicated container that stores and organizes backups.
  - **Backup Plan:** A policy specifying backup schedules, rules, and retention periods.
  - **Recovery Point:** A point-in-time snapshot capturing a resource's saved state.
- Learned how to build Backup Plans, target specific resources, and track backup jobs via tutorials.
- Understood the procedure for restoring data from backups when recovery is required.
- Recognized how AWS WAF safeguards web applications by inspecting and filtering HTTP/HTTPS requests.
- Became comfortable with Web ACLs and rule actions including Allow, Block, and Count.
- Strengthened understanding of how regular backups and request filtering work together to protect AWS workloads.
