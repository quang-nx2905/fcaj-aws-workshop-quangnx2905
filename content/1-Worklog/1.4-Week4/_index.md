---
title: "Worklog Week 4"
date: 2026-10-05
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---

# Designing Cloud Networks with Amazon VPC — Elastic Load Balancing and VPC Flow Logs

### Weekly Objectives

- Understand how Amazon VPC provides isolated virtual networks that can be managed on AWS.
- Learn the main networking components, including Subnets, Route Tables, and Internet Gateways.
- Examine how Security Groups and Network ACLs jointly protect AWS resources.
- Practice creating a VPC and linking EC2 Instances within an AWS network.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review Amazon VPC and its main purpose.<br>- Learn CIDR notation and how a VPC divides IP address ranges.<br>- Compare Public Subnets with Private Subnets. | 05/10/2026 | 05/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| 3 | - Explore Route Tables and how they define traffic destinations.<br>- Learn the purpose of Internet Gateways and NAT Gateways.<br>- Understand how resources inside a VPC communicate with the Internet. | 06/10/2026 | 06/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 4 | - Study Security Groups and Network Access Control Lists (Network ACLs).<br>- Practice setting Inbound Rules and Outbound Rules.<br>- Compare the ways Security Groups and Network ACLs filter traffic. | 07/10/2026 | 07/10/2026 | [AWS VPC Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)<br>[Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 5 | - Complete AWS VPC exercises for:<br>&emsp;+ Creating a VPC.<br>&emsp;+ Setting up Public and Private Subnets.<br>&emsp;+ Attaching an Internet Gateway.<br>&emsp;+ Updating Route Tables.<br>&emsp;+ Configuring a Security Group.<br>- Study Elastic Load Balancing and how an Application Load Balancer sends HTTP requests to healthy targets in a VPC. | 08/10/2026 | 08/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 6 | - Practice placing an EC2 Instance inside a custom VPC.<br>- Follow the steps for checking EC2 network connectivity.<br>- Clean up lab resources after the exercises to avoid unnecessary charges.<br>- Review the VPC topics studied during the week.<br>- Study VPC Flow Logs by enabling a basic flow log and checking accepted or rejected traffic for troubleshooting. | 09/10/2026 | 09/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |

---

### Learning Outcomes

- Understood that Amazon VPC creates and manages isolated virtual networks in the AWS Cloud.
- Became familiar with the main VPC components:
  - **Subnet:** Divides a VPC address range into smaller networks that are easier to manage.
  - **Route Table:** Stores rules that determine the path of network traffic.
  - **Internet Gateway:** Allows properly configured VPC resources to exchange traffic with the Internet.
  - **NAT Gateway:** Lets Private Subnet resources initiate outbound Internet connections without accepting direct inbound connections.
- Clearly distinguished Public Subnets from Private Subnets.
- Understood how Security Groups and Network ACLs apply network access controls.
- Learned to create VPCs, Subnets, Internet Gateways, and Route Tables by following AWS guides.
- Understood how EC2 Instances communicate with other resources within a VPC.
