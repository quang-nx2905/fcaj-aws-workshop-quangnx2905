---
title: "Worklog Week 12"
date: 2026-11-29
weight: 12
chapter: false
pre: "<b>1.12. </b>"
---

# Knowledge Consolidation, Tindy System Review, and Internship Report Finalization

### Weekly Objectives

- Consolidate the AWS knowledge acquired throughout the internship period.
- Conduct an end-to-end review of the Tindy application and its AWS system components.
- Organize and polish Worklog entries along with reference materials.
- Learn how to build a static report website using Hugo and deploy it with GitHub Pages.
- Perform a thorough review of all sections to finalize the internship report.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Consolidate core AWS topics studied earlier:<br>&emsp;+ IAM and EC2.<br>&emsp;+ VPC, S3, and RDS.<br>&emsp;+ CloudWatch and AWS Budgets. | 30/11/2026 | 30/11/2026 | [AWS Cloud Journey](https://cloudjourney.awsfcaj.com/)<br>[Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |
| 3 | - Revisit key concepts covering AWS Backup, AWS WAF, AWS Lambda, Amazon ECS, and AWS CloudFormation. | 01/12/2026 | 01/12/2026 | [Optimizing the System on AWS](https://cloudjourney.awsfcaj.com/3-optimize/)<br>[Container Services on AWS](https://cloudjourney.awsfcaj.com/5-container/) |
| 4 | - Inspect Tindy's end-to-end architecture and application flow.<br>- Verify the frontend delivery through CloudFront and S3, the API running on ECS/Fargate behind the ALB, and PostgreSQL data stored in Amazon RDS.<br>- Check CloudFormation stack dependencies, IAM permissions, security groups, health checks, logs, integrations, and recovery or cleanup readiness.<br>- Trace the main user flows, including sign-in, onboarding, profile management, project discovery, recruitment, and messaging.<br>- Study Amazon Route 53: Review how a hosted zone and DNS record can point a Tindy domain to the application entry point. | 02/12/2026 | 02/12/2026 | [Tindy Workshop Overview](../../5-Workshop/5.1-Overview/)<br>[AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)<br>[Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) |
| 5 | - Explore how Hugo generates static websites from Markdown content.<br>- Verify directory structure and internal navigation links across pages.<br>- Study how to host and publish the report website on GitHub Pages.<br>- Study AWS Secrets Manager: Store a sample database secret and understand how an application can retrieve it without hardcoding credentials. | 03/12/2026 | 03/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages)<br>[AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 6 | - Inspect the accuracy and visual presentation of the report website.<br>- Summarize overall learning outcomes in preparation for report submission. | 04/12/2026 | 04/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages) |

---

### Learning Outcomes

- Consolidated the AWS knowledge and study materials covered throughout the internship program.
- Connected the main AWS services learned during the program to their roles in the Tindy system.
- Traced the end-to-end Tindy architecture from CloudFront and the frontend S3 bucket to the ALB, ECS/Fargate API, and Amazon RDS PostgreSQL database.
- Reviewed the supporting services used for media storage, PDF processing, integrations, logging, and operational notifications.
- Verified the relationships and deployment order among the CloudFormation stacks and their Outputs.
- Reviewed IAM roles, permission boundaries, Security Groups, and least-privilege considerations for the application and deployment workflows.
- Checked application health checks, CloudWatch logs, monitoring signals, and the operational readiness of the deployed components.
- Mapped the main Tindy workflows, including sign-in, onboarding, profile management, project discovery, recruitment, and messaging, to the relevant application and infrastructure components.
- Prepared a checklist for identifying configuration gaps, incomplete integrations, cleanup requirements, and recovery considerations.
- Strengthened the ability to review a cloud application as an integrated system instead of evaluating each AWS service separately.
- Improved the organization of Markdown content, internal navigation, Hugo structure, and GitHub Pages deployment references.
- Structured reference resources, updated the Worklog, and prepared the internship report for final review.
