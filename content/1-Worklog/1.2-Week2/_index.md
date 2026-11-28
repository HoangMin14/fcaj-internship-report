---
title: "Week 2 — IAM: identities, policies and temporary credentials"
date: 2026-11-25
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
translationKey: "worklog-week-2"
---

**Allocated period:** 21/09/2026 – 25/09/2026 (DD/MM/YYYY).  

### Week 2 Objectives:

- Understand AWS identities, policy evaluation and role-based access.
- Build the foundation for granting the backend appropriate S3, Polly and Cognito permissions.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 21/09/2026 | Study IAM, authentication/authorization, the root user, credentials, principals and permission evaluation. | Explain who sends a request, which actions are permitted and why signing in does not grant access to every resource. |
| Tuesday | 22/09/2026 | Study IAM users/groups/roles, AssumeRole, eventual consistency and basic cross-account access. | Distinguish identities, permission groups and role sessions; map the role of each component. |
| Wednesday | 23/09/2026 | Read JSON policies, Action/Resource/Condition/Principal, ARNs and managed/inline policy types. | Read sample policies, distinguish bucket ARNs from object ARNs and check service action names. |
| Thursday | 24/09/2026 | Study policy evaluation, implicit/explicit deny, trust policies and permissions policies. | Analyse cases where an Allow still results in denial; distinguish permission to assume a role from the role's permissions. |
| Friday | 25/09/2026 | Study STS temporary credentials, EC2 instance profiles, IMDSv2 and supplementary credential-provider-chain material. | Draw how EC2 and the AWS SDK obtain credentials; explain differences between local and EC2 credential sources. |

### Week 2 Achievements:

- Understood IAM identity/access management and the difference between authentication and authorization.
- Distinguished the root user, IAM users, groups and roles; understood when roles and temporary credentials are preferable to long-term access keys.
- Read the basic JSON policy elements Effect, Action, Resource, Condition and Principal in the appropriate policy types.
- Understood implicit deny, explicit deny and how to investigate an operation denied despite an Allow.
- Distinguished trust policies from permissions policies and understood the roles of STS and EC2 instance profiles in backend AWS calls.
- Established a basis for least-privilege S3, Polly and Cognito permissions; further reading on the credential provider chain remained necessary because the original notes were incomplete.
