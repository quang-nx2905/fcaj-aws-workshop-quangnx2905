---
title: "Worklog Week 5"
date: 2026-10-12
weight: 5
chapter: false
pre: "<b>1.5. </b>"
---

# Managing Data Storage with Amazon S3 and Amazon RDS — Amazon CloudFront and Amazon DynamoDB

### Weekly Objectives

- Understand how Amazon S3 provides scalable storage for files and objects on AWS.
- Learn the essential S3 concepts of Buckets, Objects, and Storage Classes.
- Examine Amazon RDS and the process of using managed relational databases on AWS.
- Complete guided activities for creating, managing, and backing up data with AWS storage services.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review the basics of Amazon S3 and its common applications.<br>- Examine S3 Buckets, Objects, and the organization of stored files.<br>- Explore frequently used S3 Storage Classes. | 12/10/2026 | 12/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/)<br>[Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 3 | - Follow Amazon S3 exercises for:<br>&emsp;+ Creating an S3 Bucket.<br>&emsp;+ Uploading and downloading files.<br>&emsp;+ Managing Objects within a Bucket.<br>- Review S3 access policies and data-protection features.<br>- Explore Amazon CloudFront by placing it in front of an S3 bucket and comparing cached delivery with direct access. | 13/10/2026 | 13/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/)<br>[Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)<br>[Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| 4 | - Learn the purpose of Amazon RDS and its managed database features.<br>- Become familiar with relational engines such as MySQL and PostgreSQL.<br>- Examine DB Instances and the criteria for selecting suitable database specifications. | 14/10/2026 | 14/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/)<br>[Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 5 | - Practice provisioning relational databases with Amazon RDS tutorials.<br>- Learn to connect an Amazon RDS database to EC2 Instances.<br>- Examine how Security Groups control network traffic to database instances. | 15/10/2026 | 15/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/)<br>[Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 6 | - Review how Amazon RDS backups and restores are performed.<br>- Compare Automated Backups with DB Snapshots.<br>- Contrast the storage approaches used by Amazon S3 and Amazon RDS.<br>- Record and summarize the main lessons from the week.<br>- Study Amazon DynamoDB by creating a simple table, adding several items, and comparing key-value storage with the relational model in RDS. | 16/10/2026 | 16/10/2026 | [Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)<br>[AWS Cloud Journey](https://cloudjourney.awsfcaj.com/1-explore/)<br>[Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |

---

### Learning Outcomes

- Understood that Amazon S3 stores files, images, and unstructured data as objects on AWS.
- Became familiar with the main parts of Amazon S3:
  - **Bucket:** A logical container for Objects in Amazon S3.
  - **Object:** A file or unit of data stored within an S3 Bucket.
  - **Storage Class:** A storage tier selected according to access frequency and cost goals.
- Learned to create S3 Buckets, upload Objects, and manage stored information using AWS guides.
- Understood that Amazon RDS provides managed relational database hosting for engines such as MySQL and PostgreSQL.
- Learned to create DB Instances and connect them securely to EC2 Instances.
- Improved understanding of Amazon RDS protection, backup, and recovery methods.
- Clearly distinguished Amazon S3 object storage from Amazon RDS structured relational storage.
