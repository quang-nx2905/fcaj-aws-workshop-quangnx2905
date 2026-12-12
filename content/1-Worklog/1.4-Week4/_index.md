---
title: "Worklog Week 4"
date: 2026-10-05
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---

# Building Cloud Networks with Amazon VPC

### Weekly Objectives

- Understand how Amazon VPC enables isolated virtual networking management on AWS.
- Become familiar with core networking building blocks including Subnets, Route Tables, and Internet Gateways.
- Learn how Security Groups and Network ACLs work together to safeguard AWS resources.
- Practice building a VPC and connecting EC2 Instances within an AWS network environment.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Study an overview of Amazon VPC and its primary purpose.<br>- Learn CIDR notation and how IP address ranges are segmented inside a VPC.<br>- Clarify the differences between Public Subnets and Private Subnets. | 05/10/2026 | 05/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| 3 | - Examine Route Tables and how traffic paths are determined.<br>- Study the functions of Internet Gateways and NAT Gateways.<br>- Understand how VPC-hosted resources reach the Internet. | 06/10/2026 | 06/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 4 | - Explore Security Groups and Network Access Control Lists (Network ACLs).<br>- Practice configuring Inbound Rules and Outbound Rules.<br>- Compare how Security Groups and Network ACLs filter network traffic. | 07/10/2026 | 07/10/2026 | [AWS VPC Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)<br>[Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 5 | - Walk through AWS VPC hands-on guides covering:<br>&emsp;+ Creating a VPC.<br>&emsp;+ Provisioning Public and Private Subnets.<br>&emsp;+ Attaching an Internet Gateway.<br>&emsp;+ Updating Route Tables.<br>&emsp;+ Configuring a Security Group.<br>- Study Elastic Load Balancing: Review how an Application Load Balancer distributes HTTP requests to healthy targets in a VPC. | 08/10/2026 | 08/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 6 | - Learn how to deploy an EC2 Instance inside a custom VPC.<br>- Follow tutorials on verifying network connectivity to an EC2 Instance.<br>- Practice cleaning up lab resources afterward to prevent unwanted charges.<br>- Consolidate all VPC concepts covered during the week.<br>- Study VPC Flow Logs: Enable a basic flow log and inspect accepted or rejected network traffic for troubleshooting. | 09/10/2026 | 09/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/)<br>[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |

---

### Learning Outcomes

- Understood that Amazon VPC is used to provision and govern isolated virtual networks in the AWS Cloud.
- Became familiar with the essential VPC components:
  - **Subnet:** Segments a VPC IP range into smaller, manageable sub-networks.
  - **Route Table:** Contains routing rules directing where network traffic flows.
  - **Internet Gateway:** Enables bidirectional communication between VPC resources and the Internet when properly configured.
  - **NAT Gateway:** Permits Private Subnet resources to initiate outbound Internet traffic without exposing them to unsolicited inbound connections.
- Distinguished clearly between Public Subnets and Private Subnets.
- Understood how Security Groups and Network ACLs work to enforce network access controls.
- Learned the workflow for setting up a VPC, Subnets, Internet Gateways, and Route Tables via AWS guides.
- Understood how EC2 Instances communicate with surrounding resources inside a VPC.
