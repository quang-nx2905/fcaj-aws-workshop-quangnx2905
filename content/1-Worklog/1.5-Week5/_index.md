---
title: "Worklog Week 5"
date: 2026-10-12
weight: 5
chapter: false
pre: "<b>1.5. </b>"
---

# Data Storage with Amazon S3 and Amazon RDS

### Weekly Objectives

- Understand how Amazon S3 handles scalable file and object storage on AWS.
- Gain familiarity with core S3 concepts, including Buckets, Objects, and Storage Classes.
- Explore Amazon RDS and managed relational database workflows on AWS.
- Follow guided exercises covering data creation, management, and backup across AWS storage services.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Study the fundamentals of Amazon S3 and its primary use cases.<br>- Learn about S3 Buckets, Objects, and how files are organized.<br>- Survey commonly used S3 Storage Classes. | 12/10/2026 | 12/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/)<br>[Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 3 | - Walk through Amazon S3 tutorials covering:<br>&emsp;+ Creating an S3 Bucket.<br>&emsp;+ Uploading and downloading files.<br>&emsp;+ Managing Objects stored inside a Bucket.<br>- Examine access policies and data protection mechanisms in Amazon S3.<br>- Study Amazon CloudFront: Place CloudFront in front of an S3 bucket and compare cached delivery with direct access. | 13/10/2026 | 13/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/)<br>[Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>[Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 4 | - Explore what Amazon RDS is and its managed database capabilities.<br>- Get familiar with relational database engines such as MySQL and PostgreSQL.<br>- Study DB Instances and how to choose appropriate database specifications. | 14/10/2026 | 14/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/)<br>[Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 5 | - Follow tutorials on provisioning relational databases in Amazon RDS.<br>- Learn how to connect Amazon RDS databases to EC2 Instances.<br>- Study how Security Groups regulate network traffic to database instances. | 15/10/2026 | 15/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/)<br>[Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 6 | - Explore backup and restore procedures in Amazon RDS.<br>- Distinguish between Automated Backups and DB Snapshots.<br>- Contrast data storage models between Amazon S3 and Amazon RDS.<br>- Document and summarize key takeaways from the week.<br>- Study Amazon DynamoDB: Create a simple table, add a few items, and compare key-value storage with the relational model in RDS. | 16/10/2026 | 16/10/2026 | [Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)<br>[AWS Cloud Journey](https://cloudjourney.awsfcaj.com/1-explore/)<br>[Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |

---

### Learning Outcomes

- Understood that Amazon S3 provides object storage for files, images, and unstructured data on AWS.
- Became familiar with the core building blocks of Amazon S3:
  - **Bucket:** A logical container that holds Objects in Amazon S3.
  - **Object:** An individual file or data unit stored inside an S3 Bucket.
  - **Storage Class:** Storage tiers tailored to different access frequencies and cost targets.
- Learned how to create S3 Buckets, upload objects, and manage stored data through AWS guides.
- Understood that Amazon RDS offers managed relational database hosting for engines like MySQL and PostgreSQL.
- Learned how to launch DB Instances and connect them securely with EC2 Instances.
- Deepened understanding of data protection, backup strategies, and recovery options in Amazon RDS.
- Clarified the distinction between Amazon S3 for object-based storage and Amazon RDS for structured relational data.
