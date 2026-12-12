---
title: "Worklog Week 3"
date: 2026-09-28
weight: 3
chapter: false
pre: "<b>1.3. </b>"
---

# Exploring Virtual Servers with Amazon EC2

### Weekly Objectives

- Gain an overview of Amazon EC2 and how virtual servers operate on AWS.
- Become familiar with core EC2 components, including Instances, AMIs, Key Pairs, and Security Groups.
- Practice the workflow for launching, connecting to, and managing EC2 Instances.
- Explore block-level data storage using Amazon Elastic Block Store (EBS).

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Study the concept and purpose of Amazon EC2.<br>- Explore EC2 Instance Types and criteria for choosing appropriate configurations.<br>- Become familiar with Amazon Machine Images (AMIs) and Key Pairs. | 28/09/2026 | 28/09/2026 | [Amazon EC2 Workshop](https://000004.awsfcaj.com/) |
| 3 | - Learn the procedure for launching an EC2 Instance via the AWS Management Console.<br>- Practice selecting an AMI, Instance Type, and Key Pair.<br>- Examine how Security Groups regulate network access to EC2 Instances. | 29/09/2026 | 29/09/2026 | [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)<br>[Amazon EC2 Workshop](https://000004.awsfcaj.com/) |
| 4 | - Walk through tutorials for connecting to EC2 Instances over SSH.<br>- Distinguish between Public IP and Private IP addresses and understand Key Pair authentication.<br>- Practice essential Linux commands when operating EC2 Instances.<br>- Study AWS Systems Manager Session Manager: Connect to an EC2 instance without opening SSH to the public Internet and review basic session logs. | 30/09/2026 | 30/09/2026 | [Connect to EC2 using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)<br>[AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| 5 | - Study EC2 Instance lifecycle operations:<br>&emsp;+ Start.<br>&emsp;+ Stop.<br>&emsp;+ Reboot.<br>&emsp;+ Terminate.<br>- Clarify the difference between stopping and terminating an EC2 Instance.<br>- Learn how to monitor EC2 Instance states.<br>- Study Amazon EC2 Auto Scaling: Create a simple Auto Scaling configuration and understand how desired, minimum, and maximum capacity work. | 01/10/2026 | 01/10/2026 | [EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)<br>[Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |
| 6 | - Explore Amazon EBS for providing storage to EC2 Instances.<br>- Follow tutorials on creating and attaching EBS Volumes to EC2 Instances.<br>- Study EBS Snapshots and how they support data backup.<br>- Consolidate all EC2 topics covered throughout the week. | 02/10/2026 | 02/10/2026 | [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)<br>[Amazon EC2 Workshop](https://000004.awsfcaj.com/) |

---

### Learning Outcomes

- Understood that Amazon EC2 is an AWS service for provisioning and managing scalable virtual servers in the cloud.
- Became well-acquainted with the primary EC2 building blocks:
  - **Instance:** A virtual server running on AWS infrastructure.
  - **AMI:** A preconfigured image template used to launch EC2 Instances.
  - **Key Pair:** A cryptographic key pair used to authenticate connections to EC2 Instances.
  - **Security Group:** A virtual firewall regulating inbound and outbound traffic for EC2.
- Learned how to launch an EC2 Instance and select suitable specifications through AWS tutorials.
- Understood how to establish SSH connections to Linux EC2 Instances and use foundational Linux commands.
- Distinguished clearly between Start, Stop, Reboot, and Terminate instance actions.
- Understood that Amazon EBS supplies persistent block storage for EC2 Instances and that EBS Snapshots enable data backups.
