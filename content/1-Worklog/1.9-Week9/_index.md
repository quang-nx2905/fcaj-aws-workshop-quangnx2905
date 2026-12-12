---
title: "Worklog Week 9"
date: 2026-11-09
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

# Deployment and Infrastructure Automation with AWS CloudFormation

### Weekly Objectives

- Understand how AWS CloudFormation provisions and manages AWS infrastructure resources.
- Gain familiarity with Infrastructure as Code (IaC) principles.
- Learn the structure and relationship of CloudFormation Templates and Stacks.
- Explore workflows for creating, updating, and deleting resources with CloudFormation.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Study an overview of AWS CloudFormation and its core capabilities.<br>- Learn the concept of Infrastructure as Code (IaC).<br>- Examine the advantages of defining and managing multiple AWS resources in a single Template. | 09/11/2026 | 09/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 3 | - Study how CloudFormation Templates map to deployed Stacks.<br>- Familiarize myself with authoring Templates in YAML or JSON.<br>- Examine fundamental sections inside a Template:<br>&emsp;+ Parameters.<br>&emsp;+ Resources.<br>&emsp;+ Outputs. | 10/11/2026 | 10/11/2026 | [CloudFormation Template Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/template-anatomy.html)<br>[AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 4 | - Follow AWS CloudFormation tutorials covering:<br>&emsp;+ Preparing a Template file.<br>&emsp;+ Launching a Stack.<br>&emsp;+ Monitoring Stack creation status.<br>&emsp;+ Inspecting the provisioned AWS resources.<br>- Understand how CloudFormation parses Templates to provision infrastructure.<br>- Study AWS CodeBuild: Create a simple build project and review how source code is compiled and tested in a managed environment. | 11/11/2026 | 11/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) |
| 5 | - Study how to update an existing CloudFormation Stack after modifying its Template.<br>- Gain familiarity with Change Sets to preview modifications before applying updates.<br>- Learn how to monitor Stack events during updates.<br>- Study AWS CodePipeline: Understand the basic source, build, and deploy stages of a pipeline connected to infrastructure changes. | 12/11/2026 | 12/11/2026 | [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)<br>[AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) |
| 6 | - Learn how to delete CloudFormation Stacks once resources are no longer required.<br>- Examine how CloudFormation handles resource cleanup and retention policies during deletion. | 13/11/2026 | 13/11/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/)<br>[AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |

---

### Learning Outcomes

- Understood that AWS CloudFormation enables automated creation and management of AWS resources via declarative configuration files.
- Grasped Infrastructure as Code (IaC) as managing cloud infrastructure through code rather than manual provisioning.
- Became familiar with core CloudFormation concepts:
  - **Template:** A YAML or JSON file describing AWS resources and their configurations.
  - **Stack:** A unified collection of AWS resources provisioned and managed by CloudFormation.
  - **Parameters:** Customizable input values supplied when creating or updating a Stack.
  - **Resources:** Declarations specifying the AWS resources to provision.
  - **Outputs:** Exported values or details surfaced after Stack deployment.
- Learned the end-to-end steps for preparing Templates, deploying Stacks, and verifying status via tutorials.
- Understood how Stacks are updated upon Template changes and how Change Sets help preview impacts safely.
- Learned how to tear down Stacks and verify resource cleanup when environments are decommissioned.
- Recognized that AWS CloudFormation improves consistency and repeatability in AWS infrastructure management.
