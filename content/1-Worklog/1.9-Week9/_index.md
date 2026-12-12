---
title: "Worklog Week 9"
date: 2026-11-09
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

# Automating Deployment and Infrastructure with AWS CloudFormation — AWS CodeBuild and AWS CodePipeline

### Weekly Objectives

- Understand how AWS CloudFormation creates and manages infrastructure resources.
- Become familiar with Infrastructure as Code (IaC) principles.
- Learn how CloudFormation Templates and Stacks are structured and related.
- Explore the process of creating, updating, and removing resources with CloudFormation.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review AWS CloudFormation and its main capabilities.<br>- Learn the idea of Infrastructure as Code (IaC).<br>- Examine the benefits of describing and managing several AWS resources in one Template. | 09/11/2026 | 09/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 3 | - Learn how CloudFormation Templates correspond to deployed Stacks.<br>- Practice writing Templates in YAML or JSON.<br>- Review the main sections of a Template:<br>&emsp;+ Parameters.<br>&emsp;+ Resources.<br>&emsp;+ Outputs. | 10/11/2026 | 10/11/2026 | [CloudFormation Template Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/template-anatomy.html)<br>[AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 4 | - Complete CloudFormation exercises for:<br>&emsp;+ Preparing a Template file.<br>&emsp;+ Creating a Stack.<br>&emsp;+ Monitoring Stack creation status.<br>&emsp;+ Checking the AWS resources that were provisioned.<br>- Learn how CloudFormation interprets Templates to create infrastructure.<br>- Study AWS CodeBuild by creating a simple build project and reviewing how source code is compiled and tested in a managed environment. | 11/11/2026 | 11/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) |
| 5 | - Learn to update an existing CloudFormation Stack after changing its Template.<br>- Explore Change Sets for previewing modifications before applying them.<br>- Practice monitoring Stack events during an update.<br>- Study AWS CodePipeline and its basic source, build, and deploy stages when connected to infrastructure changes. | 12/11/2026 | 12/11/2026 | [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) |
| 6 | - Practice deleting CloudFormation Stacks when their resources are no longer needed.<br>- Examine how CloudFormation performs cleanup and applies retention policies during deletion. | 13/11/2026 | 13/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |

---

### Learning Outcomes

- Understood that AWS CloudFormation automates the creation and management of AWS resources through declarative files.
- Understood IaC as managing cloud infrastructure with code instead of provisioning each resource manually.
- Became familiar with the main CloudFormation concepts:
  - **Template:** A YAML or JSON file that describes AWS resources and their settings.
  - **Stack:** A single collection of AWS resources created and managed by CloudFormation.
  - **Parameters:** Input values that can be customized during Stack creation or update.
  - **Resources:** Declarations of the AWS resources to be provisioned.
  - **Outputs:** Values or details made available after a Stack is deployed.
- Learned the complete workflow for preparing Templates, deploying Stacks, and checking their status.
- Understood how Template changes update Stacks and how Change Sets preview their effects safely.
- Learned to remove Stacks and confirm that resources are cleaned up when an environment is retired.
- Recognized that CloudFormation makes AWS infrastructure management more consistent and repeatable.
