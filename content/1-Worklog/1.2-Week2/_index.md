---
title: "Worklog Week 2"
date: 2026-09-21
weight: 2
chapter: false
pre: "<b>1.2. </b>"
---

# Identity Management and Access Control with AWS IAM

### Weekly Objectives

- Understand the role of AWS Identity and Access Management (IAM) in managing identities and governing access permissions on AWS.
- Learn the core concepts of IAM Users, Groups, Policies, and Roles.
- Practice standard workflows for managing users and assigning permissions.
- Strengthen understanding of AWS account protection and security best practices.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Study an overview of AWS IAM and its core purpose.<br>- Examine how IAM Users and IAM Groups are structured.<br>- Distinguish between the Root User and IAM Users. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html) |
| 3 | - Study how IAM Policies define and grant access permissions.<br>- Examine common managed policies including ReadOnlyAccess and AdministratorAccess.<br>- Learn how to inspect and verify user permissions.<br>- Study IAM Access Analyzer: Review a policy and use Access Analyzer to identify permissions or resource access that may be broader than expected. | 22/09/2026 | 22/09/2026 | [IAM Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)<br>[AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) |
| 4 | - Follow hands-on AWS IAM tutorials covering:<br>&emsp;+ Creating an IAM User.<br>&emsp;+ Creating an IAM Group.<br>&emsp;+ Adding a User to a Group.<br>&emsp;+ Attaching permission policies to a Group.<br>- Practice signing in with an IAM User account. | 23/09/2026 | 23/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Documentation](https://docs.aws.amazon.com/iam/) |
| 5 | - Explore IAM Roles and common scenarios where they are applied on AWS.<br>- Follow tutorials on creating IAM Roles and performing a Switch Role.<br>- Understand why Amazon EC2 and other AWS services rely on IAM Roles to access AWS resources securely.<br>- Study AWS Security Token Service (STS): Learn how IAM Roles provide temporary credentials and practice a simple role-switching workflow. | 24/09/2026 | 24/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)<br>[AWS Security Token Service (STS)](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) |
| 6 | - Consolidate practices for managing IAM Users, Groups, Policies, and Roles.<br>- Study the Principle of Least Privilege.<br>- Review how Multi-Factor Authentication (MFA) safeguards AWS accounts.<br>- Document and summarize the week's key takeaways. | 25/09/2026 | 25/09/2026 | [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[AWS IAM Workshop](https://000002.awsfcaj.com/) |

---

### Learning Outcomes

- Understood how AWS IAM serves as the central service for managing identities and controlling access to AWS resources.
- Clarified the operational differences between the Root User and IAM Users.
- Mastered the four foundational IAM elements:
  - **IAM User:** An identity representing an individual or application interacting with AWS.
  - **IAM Group:** A collection of IAM Users managed with shared permission policies.
  - **IAM Policy:** A JSON document specifying allowed or denied actions on AWS resources.
  - **IAM Role:** A mechanism that grants temporary permissions to trusted users or AWS services.
- Learned how to provision IAM Users, organize Groups, and attach permissions through AWS tutorials.
- Understood how IAM Roles enable services such as Amazon EC2 to access other AWS resources without hardcoded credentials.
- Reinforced understanding of MFA and disciplined permission management to bolster AWS account security.
