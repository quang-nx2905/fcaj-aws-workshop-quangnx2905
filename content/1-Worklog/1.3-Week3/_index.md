---
title: "Worklog Week 3"
date: 2026-09-28
weight: 3
chapter: false
pre: "<b>1.3. </b>"
---

# Working with Virtual Servers through Amazon EC2 — Systems Manager Session Manager and EC2 Auto Scaling

### Weekly Objectives

- Develop an overall view of Amazon EC2 and the way virtual servers run on AWS.
- Learn the main EC2 components: Instances, AMIs, Key Pairs, and Security Groups.
- Practice launching, connecting to, and administering EC2 Instances.
- Examine block storage through Amazon Elastic Block Store (EBS).

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review the purpose and basic idea of Amazon EC2.<br>- Examine EC2 Instance Types and how to select a suitable configuration.<br>- Get acquainted with Amazon Machine Images (AMIs) and Key Pairs. | 28/09/2026 | 28/09/2026 | [Amazon EC2 Workshop](https://000004.awsfcaj.com/) |
| 3 | - Follow the process for launching an EC2 Instance from the AWS Management Console.<br>- Practice choosing an AMI, Instance Type, and Key Pair.<br>- Learn how Security Groups control network access to EC2 Instances. | 29/09/2026 | 29/09/2026 | [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)<br>[Amazon EC2 Workshop](https://000004.awsfcaj.com/) |
| 4 | - Use tutorials to connect to EC2 Instances through SSH.<br>- Compare Public IP and Private IP addresses and review Key Pair-based authentication.<br>- Practice essential Linux commands while working with EC2 Instances.<br>- Study AWS Systems Manager Session Manager by connecting to an EC2 instance without exposing SSH to the public Internet and reviewing basic session logs. | 30/09/2026 | 30/09/2026 | [Connect to EC2 using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)<br>[AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| 5 | - Review the EC2 Instance lifecycle actions:<br>&emsp;+ Start.<br>&emsp;+ Stop.<br>&emsp;+ Reboot.<br>&emsp;+ Terminate.<br>- Distinguish stopping an EC2 Instance from terminating it.<br>- Learn to observe EC2 Instance states.<br>- Explore Amazon EC2 Auto Scaling by creating a simple configuration and reviewing desired, minimum, and maximum capacity. | 01/10/2026 | 01/10/2026 | [EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)<br>[Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |
| 6 | - Examine how Amazon EBS supplies storage for EC2 Instances.<br>- Practice creating EBS Volumes and attaching them to EC2 Instances.<br>- Learn how EBS Snapshots can be used for data backup.<br>- Review all EC2 subjects covered during the week. | 02/10/2026 | 02/10/2026 | [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)<br>[Amazon EC2 Workshop](https://000004.awsfcaj.com/) |

---

### Learning Outcomes

- Understood that Amazon EC2 provides a way to create and manage scalable virtual servers in the AWS Cloud.
- Became familiar with the main EC2 building blocks:
  - **Instance:** A virtual server hosted on AWS infrastructure.
  - **AMI:** A prepared image template for launching EC2 Instances.
  - **Key Pair:** A cryptographic pair used to authenticate access to EC2 Instances.
  - **Security Group:** A virtual firewall that controls EC2 inbound and outbound traffic.
- Learned to launch an EC2 Instance and choose appropriate specifications through AWS exercises.
- Learned to connect to Linux EC2 Instances with SSH and run basic Linux commands.
- Clearly differentiated the Start, Stop, Reboot, and Terminate actions.
- Understood that Amazon EBS offers persistent block storage for EC2 and that EBS Snapshots support backups.
