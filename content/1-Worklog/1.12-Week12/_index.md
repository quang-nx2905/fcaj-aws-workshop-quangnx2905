---
title: "Worklog Week 12"
date: 2026-11-29
weight: 12
chapter: false
pre: "<b>1.12. </b>"
---

# Consolidating Knowledge, Reviewing Tindy, and Finalizing the Internship Report — Amazon Route 53 and AWS Secrets Manager

### Weekly Objectives

- Organize the AWS knowledge gained during the internship.
- Review the Tindy application and its AWS components from end to end.
- Arrange and refine the Worklog entries and supporting references.
- Learn to create a static report website with Hugo and publish it through GitHub Pages.
- Check every section carefully before finalizing the internship report.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review the core AWS subjects studied previously:<br>&emsp;+ IAM and EC2.<br>&emsp;+ VPC, S3, and RDS.<br>&emsp;+ CloudWatch and AWS Budgets. | 30/11/2026 | 30/11/2026 | [AWS Cloud Journey](https://cloudjourney.awsfcaj.com/)<br>[Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |
| 3 | - Revisit the main concepts of AWS Backup, AWS WAF, AWS Lambda, Amazon ECS, and AWS CloudFormation. | 01/12/2026 | 01/12/2026 | [Optimizing the System on AWS](https://cloudjourney.awsfcaj.com/3-optimize/)<br>[Container Services on AWS](https://cloudjourney.awsfcaj.com/5-container/) |
| 4 | - Review Tindy's application flow and end-to-end architecture.<br>- Confirm that the frontend is delivered through CloudFront and S3, the API runs on ECS/Fargate behind the ALB, and PostgreSQL data is stored in Amazon RDS.<br>- Inspect CloudFormation stack dependencies, IAM permissions, Security Groups, health checks, logs, integrations, and readiness for recovery or cleanup.<br>- Trace the main user journeys, including sign-in, onboarding, profile management, project discovery, recruitment, and messaging.<br>- Study Amazon Route 53 by reviewing how a hosted zone and DNS record can direct a Tindy domain to the application's entry point. | 02/12/2026 | 02/12/2026 | [Tindy Workshop Overview](../../5-Workshop/5.1-Overview/)<br>[AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)<br>[Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) |
| 5 | - Learn how Hugo builds static websites from Markdown files.<br>- Check the directory layout and internal navigation links between pages.<br>- Study hosting and publishing the report website through GitHub Pages.<br>- Study AWS Secrets Manager by storing a sample database secret and reviewing how an application retrieves it without hardcoded credentials. | 03/12/2026 | 03/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages)<br>[AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 6 | - Check the report website for content accuracy and visual quality.<br>- Summarize the overall learning results in preparation for submitting the report. | 04/12/2026 | 04/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/)<br>[GitHub Pages Documentation](https://docs.github.com/en/pages) |

---

### Learning Outcomes

- Consolidated the AWS knowledge and learning materials covered throughout the internship.
- Linked the main AWS services studied in the program to their functions within Tindy.
- Followed Tindy's end-to-end architecture from CloudFront and the frontend S3 bucket through the ALB and ECS/Fargate API to the Amazon RDS PostgreSQL database.
- Reviewed supporting services for media storage, PDF processing, integrations, logging, and operational notifications.
- Confirmed the relationships, deployment sequence, and Outputs of the CloudFormation stacks.
- Reviewed IAM roles, permission boundaries, Security Groups, and least-privilege concerns in application and deployment workflows.
- Checked health checks, CloudWatch logs, monitoring signals, and the operational readiness of deployed components.
- Connected Tindy's main workflows—sign-in, onboarding, profile management, project discovery, recruitment, and messaging—to the relevant application and infrastructure components.
- Created a checklist for configuration gaps, incomplete integrations, cleanup needs, and recovery considerations.
- Improved the ability to assess a cloud application as one integrated system rather than reviewing every AWS service in isolation.
- Improved the organization of Markdown content, internal links, Hugo structure, and GitHub Pages deployment references.
- Organized reference materials, updated the Worklog, and prepared the internship report for final review.
