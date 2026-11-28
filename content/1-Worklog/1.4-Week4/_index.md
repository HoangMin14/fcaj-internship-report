---
title: "Week 4 — EC2: compute, storage and connectivity"
date: 2026-11-25
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
translationKey: "worklog-week-4"
---

**Allocated period:** 05/10/2026 – 09/10/2026 (DD/MM/YYYY).  

### Week 4 Objectives:

- Understand EC2 sizing, AMIs, networking and operating responsibilities.
- Explain storage lifecycle behaviour and SSH connection requirements.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 05/10/2026 | Compare traditional infrastructure with cloud; study pay-as-you-go, elasticity and EC2 operating responsibilities. | Distinguish AWS-managed responsibilities from the operating system, runtime and application managed by the customer. |
| Tuesday | 06/10/2026 | Study EC2 instances, CPU/RAM/disk/network and placement within Region/AZ/VPC/subnet. | Draw the backend server's placement and explain the role of each resource. |
| Wednesday | 07/10/2026 | Study AMIs, instance types and lab sizing choices. | Prepare an instance configuration checklist and distinguish the machine image from CPU/RAM capacity. |
| Thursday | 08/10/2026 | Study EBS/Instance Store, root volumes and storage lifecycle behaviour. | Explain data persistence across reboot/stop/terminate; inspect DeleteOnTermination rather than assuming EBS always survives. |
| Friday | 09/10/2026 | Study Security Groups, ports, key pairs and SSH usernames for the chosen AMI. | Explain the SSH path, network permissions and key authentication; protect the private key appropriately. |

### Week 4 Achievements:

- Understood EC2's role in running a backend and compared cloud servers with traditional infrastructure operations.
- Understood CPU, RAM, storage and networking considerations for selecting application capacity.
- Distinguished AMIs from instance types and prepared a configuration checklist before launching an instance.
- Compared EBS with Instance Store and the effects of reboot, stop and terminate; learned to check DeleteOnTermination.
- Understood SSH requirements: server address, routing, Security Group, AMI-specific username and the correct private key.
- Understood operating-system/application responsibilities and monitoring needs; recognised that scaling or recovery requires additional configuration.
