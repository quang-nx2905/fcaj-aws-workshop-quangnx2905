---
title: "Worklog Week 2"
date: 2026-09-21
weight: 2
chapter: false
pre: "<b>1.2. </b>"
---

# Managing Identities and Permissions with AWS IAM — IAM Access Analyzer and AWS STS

### Weekly Objectives

- Understand how AWS Identity and Access Management (IAM) handles identities and controls permissions across AWS.
- Become familiar with IAM Users, Groups, Policies, and Roles.
- Practice common procedures for creating users and granting access.
- Reinforce AWS account protection and secure permission-management practices.

---

### Weekly Activities

| Day | Activities | Start Date | Completion Date | References |
|---|---|---|---|---|
| 2 | - Review the purpose and basic operation of AWS IAM.<br>- Examine the organization of IAM Users and IAM Groups.<br>- Compare the Root User with standard IAM Users. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html) |
| 3 | - Learn how IAM Policies specify and assign access rights.<br>- Review managed policies such as ReadOnlyAccess and AdministratorAccess.<br>- Practice checking and confirming the permissions assigned to a user.<br>- Use IAM Access Analyzer to review a policy and detect permissions or resource access that is wider than intended. | 22/09/2026 | 22/09/2026 | [IAM Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)<br>[AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) |
| 4 | - Complete AWS IAM exercises for:<br>&emsp;+ Creating an IAM User.<br>&emsp;+ Creating an IAM Group.<br>&emsp;+ Placing a User in a Group.<br>&emsp;+ Attaching permission policies to a Group.<br>- Practice logging in through an IAM User account. | 23/09/2026 | 23/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Documentation](https://docs.aws.amazon.com/iam/) |
| 5 | - Examine IAM Roles and the situations in which AWS uses them.<br>- Follow the steps for creating an IAM Role and switching roles.<br>- Understand how EC2 and other AWS services use IAM Roles to reach resources securely.<br>- Study AWS Security Token Service (STS), including temporary credentials issued through IAM Roles, and perform a basic role-switching exercise. | 24/09/2026 | 24/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)<br>[AWS Security Token Service (STS)](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) |
| 6 | - Review the management workflow for IAM Users, Groups, Policies, and Roles.<br>- Learn the Principle of Least Privilege.<br>- Revisit how Multi-Factor Authentication (MFA) protects AWS accounts.<br>- Record and summarize the main lessons from the week. | 25/09/2026 | 25/09/2026 | [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[AWS IAM Workshop](https://000002.awsfcaj.com/) |

---

### Learning Outcomes

- Understood that AWS IAM is the central service for handling identities and governing access to AWS resources.
- Clearly distinguished the way the Root User and IAM Users operate.
- Became familiar with the four basic IAM components:
  - **IAM User:** An identity for a person or application that interacts with AWS.
  - **IAM Group:** A set of IAM Users managed through common permission policies.
  - **IAM Policy:** A JSON document that defines permitted or denied actions on AWS resources.
  - **IAM Role:** A method for giving temporary permissions to trusted users or AWS services.
- Learned to create IAM Users, arrange them in Groups, and attach permissions through AWS exercises.
- Understood how IAM Roles let services such as Amazon EC2 use other AWS resources without embedding credentials.
- Strengthened knowledge of MFA and controlled permission assignment as measures for protecting AWS accounts.
