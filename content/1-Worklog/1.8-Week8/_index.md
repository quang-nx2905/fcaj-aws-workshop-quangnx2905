---
title: "Worklog Week 8"
date: 2026-11-02
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

# Serverless Computing with AWS Lambda and Container Technologies

### Weekly Objectives

- Understand AWS Lambda and how to execute code without managing underlying servers.
- Become familiar with Docker and containerization concepts.
- Explore Amazon ECS and workflows for deploying containerized applications.
- Contrast the characteristics and appropriate use cases of Amazon EC2, AWS Lambda, and Amazon ECS.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Study what AWS Lambda is and its role in modern cloud architectures.<br>- Explore Serverless Computing and event-driven code execution.<br>- Familiarize myself with Lambda Functions and Triggers. | 02/11/2026 | 02/11/2026 | [AWS Lambda Workshop](https://000022.awsfcaj.com/)<br>[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 3 | - Walk through AWS Lambda tutorials covering:<br>&emsp;+ Creating a Lambda Function.<br>&emsp;+ Selecting a runtime programming language.<br>&emsp;+ Reviewing guided hands-on examples.<br>&emsp;+ Testing functions and inspecting execution outputs.<br>- Learn how to inspect Lambda execution logs in Amazon CloudWatch. | 03/11/2026 | 03/11/2026 | [AWS Lambda Workshop](https://000022.awsfcaj.com/)<br>[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 4 | - Explore Docker and the core principles of container technology.<br>- Distinguish between Docker Images and Docker Containers.<br>- Contrast Containers with traditional Virtual Machines.<br>- Practice fundamental Docker CLI commands using official guides. | 04/11/2026 | 04/11/2026 | [Docker Workshop](https://000015.awsfcaj.com/)<br>[Docker Documentation](https://docs.docker.com/get-started/) |
| 5 | - Study Amazon ECS and container orchestration on AWS.<br>- Familiarize myself with essential ECS components:<br>&emsp;+ Cluster.<br>&emsp;+ Task Definition.<br>&emsp;+ Service.<br>- Learn how AWS Fargate runs containers without provisioning EC2 servers.<br>- Study Amazon Elastic Container Registry (ECR): Create a repository, push a sample Docker image, and connect the image URI to an ECS task definition. | 05/11/2026 | 05/11/2026 | [Amazon ECS Workshop](https://000016.awsfcaj.com/)<br>[Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)<br>[Amazon Elastic Container Registry (ECR)](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| 6 | - Follow tutorials on deploying applications with Amazon ECS.<br>- Understand how Container Images pair with Task Definitions.<br>- Compare Amazon EC2, AWS Lambda, and Amazon ECS to clarify when to choose each compute option.<br>- Study Amazon API Gateway: Create a simple HTTP API endpoint and understand how it can invoke a Lambda function. | 06/11/2026 | 06/11/2026 | [Amazon ECS Workshop](https://000016.awsfcaj.com/)<br>[AWS Compute Services](https://aws.amazon.com/products/compute/)<br>[Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |

---

### Learning Outcomes

- Understood that AWS Lambda provides serverless compute for executing code in response to events without server administration.
- Became familiar with Lambda Functions, Triggers, and verifying execution results.
- Learned how Docker packages applications alongside their runtime dependencies into portable containers.
- Clarified the distinction between Docker Images and Docker Containers.
- Gained familiarity with core Amazon ECS building blocks:
  - **Cluster:** A logical pool organizing tasks and services.
  - **Task Definition:** A blueprint specifying container configurations and resource settings.
  - **Service:** Ensures the desired count of running tasks is maintained.
- Understood that AWS Fargate enables serverless container execution without managing EC2 instances.
- Distinguished the key differences and primary use cases across Amazon EC2, AWS Lambda, and Amazon ECS.
