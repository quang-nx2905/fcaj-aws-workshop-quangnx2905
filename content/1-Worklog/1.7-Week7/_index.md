---
title: "Worklog Week 7"
date: 2026-10-26
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

# AWS Data Backup and Web Application Protection — AWS KMS and Amazon GuardDuty

### Weekly Objectives

- Learn how AWS Backup centralizes and automates backups in AWS.
- Become familiar with Backup Vaults, Backup Plans, and the process of restoring data.
- Understand AWS WAF and its role in protecting web applications from unwanted traffic.
- Practice managing backup rules and controlling requests sent to web applications.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review the purpose and features of AWS Backup.<br>- Learn about Backup Vaults, Backup Plans, and Recovery Points.<br>- Examine supported AWS resources such as EC2, EBS, and RDS.<br>- Study AWS Key Management Service (KMS) by learning how a KMS key encrypts backup data and reviewing the basic permissions required to use it. | 26/10/2026 | 26/10/2026 | [AWS Backup Workshop](https://000013.awsfcaj.com/)<br>[AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)<br>[AWS Key Management Service (KMS)](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | - Complete AWS Backup exercises for:<br>&emsp;+ Creating a Backup Vault.<br>&emsp;+ Defining a Backup Plan.<br>&emsp;+ Selecting resources to protect.<br>&emsp;+ Scheduling automatic backups.<br>- Learn to monitor the status of backup jobs. | 27/10/2026 | 27/10/2026 | [AWS Backup Workshop](https://000013.awsfcaj.com/) |
| 4 | - Examine how data is restored from available backups.<br>- Become familiar with Recovery Points and Restore Jobs.<br>- Learn to verify backups and set retention lifecycles. | 28/10/2026 | 28/10/2026 | [AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)<br>[AWS Backup Workshop](https://000013.awsfcaj.com/) |
| 5 | - Explore AWS WAF as an application-layer security service.<br>- Learn about Web ACLs and rule groups used to protect web applications.<br>- Understand how AWS WAF examines incoming HTTP and HTTPS traffic. | 29/10/2026 | 29/10/2026 | [AWS WAF Workshop](https://000026.awsfcaj.com/)<br>[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) |
| 6 | - Practice creating Web ACLs and attaching security rules.<br>- Review AWS WAF rule actions:<br>&emsp;+ Allow.<br>&emsp;+ Block.<br>&emsp;+ Count.<br>- Learn to monitor web requests that are blocked.<br>- Record and summarize the main lessons from the week.<br>- Study Amazon GuardDuty by enabling a basic detector and reviewing the purpose of security findings without conducting advanced investigation. | 30/10/2026 | 30/10/2026 | [AWS WAF Workshop](https://000026.awsfcaj.com/)<br>[AWS WAF Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)<br>[Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) |

---

### Learning Outcomes

- Understood that AWS Backup centrally manages the backup and restoration of AWS data.
- Became familiar with the main AWS Backup components:
  - **Backup Vault:** A dedicated container for storing and organizing backups.
  - **Backup Plan:** A policy that defines schedules, rules, and retention periods.
  - **Recovery Point:** A point-in-time copy representing a resource's saved state.
- Learned to create Backup Plans, select protected resources, and follow backup jobs through tutorials.
- Understood how to restore data from a backup when recovery is needed.
- Recognized that AWS WAF protects web applications by inspecting and filtering HTTP/HTTPS requests.
- Became comfortable using Web ACLs and the Allow, Block, and Count actions.
- Strengthened understanding of how scheduled backups and request filtering jointly protect AWS workloads.
