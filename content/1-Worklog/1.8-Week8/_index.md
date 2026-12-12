---
title: "Worklog Week 8"
date: 2026-11-02
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

# Serverless Computing with AWS Lambda and Containers — Amazon ECR and Amazon API Gateway

### Weekly Objectives

- Understand AWS Lambda and how it runs code without requiring server management.
- Learn the basic ideas behind Docker and containerization.
- Examine Amazon ECS and the process of deploying applications in containers.
- Compare Amazon EC2, AWS Lambda, and Amazon ECS and when each option is appropriate.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review AWS Lambda and its place in modern cloud architectures.<br>- Explore Serverless Computing and event-triggered code execution.<br>- Become familiar with Lambda Functions and Triggers. | 02/11/2026 | 02/11/2026 | [AWS Lambda Workshop](https://000022.awsfcaj.com/)<br>[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 3 | - Complete AWS Lambda exercises for:<br>&emsp;+ Creating a Lambda Function.<br>&emsp;+ Choosing a runtime language.<br>&emsp;+ Following guided practical examples.<br>&emsp;+ Testing functions and checking execution results.<br>- Learn to view Lambda execution logs in Amazon CloudWatch. | 03/11/2026 | 03/11/2026 | [AWS Lambda Workshop](https://000022.awsfcaj.com/)<br>[AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 4 | - Examine Docker and the basic principles of container technology.<br>- Differentiate Docker Images from Docker Containers.<br>- Compare Containers with traditional Virtual Machines.<br>- Practice essential Docker CLI commands from the official guides. | 04/11/2026 | 04/11/2026 | [Docker Workshop](https://000015.awsfcaj.com/)<br>[Docker Documentation](https://docs.docker.com/get-started/) |
| 5 | - Learn about Amazon ECS and container orchestration on AWS.<br>- Review the main ECS components:<br>&emsp;+ Cluster.<br>&emsp;+ Task Definition.<br>&emsp;+ Service.<br>- Understand how AWS Fargate runs containers without creating EC2 servers.<br>- Study Amazon Elastic Container Registry (ECR) by creating a repository, pushing a sample Docker image, and linking its image URI to an ECS task definition. | 05/11/2026 | 05/11/2026 | [Amazon ECS Workshop](https://000016.awsfcaj.com/)<br>[Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)<br>[Amazon Elastic Container Registry (ECR)](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| 6 | - Follow exercises for deploying applications through Amazon ECS.<br>- Learn how Container Images are used with Task Definitions.<br>- Compare EC2, Lambda, and ECS to determine the appropriate compute choice for different situations.<br>- Study Amazon API Gateway by creating a simple HTTP API endpoint and reviewing how it can invoke a Lambda function. | 06/11/2026 | 06/11/2026 | [Amazon ECS Workshop](https://000016.awsfcaj.com/)<br>[AWS Compute Services](https://aws.amazon.com/products/compute/)<br>[Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |

---

### Learning Outcomes

- Understood that AWS Lambda executes code in response to events without requiring server administration.
- Became familiar with Lambda Functions, Triggers, and checking execution results.
- Learned that Docker bundles applications and their runtime dependencies into portable containers.
- Clearly distinguished Docker Images from Docker Containers.
- Became familiar with the main Amazon ECS building blocks:
  - **Cluster:** A logical pool used to organize tasks and services.
  - **Task Definition:** A blueprint describing container settings and resource requirements.
  - **Service:** Maintains the requested number of running tasks.
- Understood that AWS Fargate runs containers in a serverless manner without managing EC2 Instances.
- Distinguished the main differences and use cases of Amazon EC2, AWS Lambda, and Amazon ECS.
