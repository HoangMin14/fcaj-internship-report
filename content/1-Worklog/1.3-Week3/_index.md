---
title: "Week 3 — VPC: subnets, routing and network controls"
date: 2026-11-25
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
translationKey: "worklog-week-3"
---

**Allocated period:** 28/09/2026 – 02/10/2026 (DD/MM/YYYY).  

### Week 3 Objectives:

- Understand how Regions, Availability Zones, VPCs and subnets fit together.
- Trace network traffic and compare Security Groups with Network ACLs before deploying EC2.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 28/09/2026 | Study VPCs and supplement missing notes about Regions, AZs, IPv4/CIDR, subnets and public/private IP addresses. | Draw a VPC within a Region, place subnets in AZs and identify address ranges. |
| Tuesday | 29/09/2026 | Study route tables, destinations/targets, local routes, Internet Gateways and public subnets. | Read route tables, trace EC2 Internet access and check related IP/routing requirements. |
| Wednesday | 30/09/2026 | Study Security Groups, inbound/outbound rules, allow rules and stateful behaviour. | Explain ports, sources and return traffic; distinguish network firewalls from application authentication. |
| Thursday | 01/10/2026 | Study default/custom NACLs, associations, rule order, Allow/Deny and stateless behaviour. | Compare SGs and NACLs and simulate checking traffic in both directions. |
| Friday | 02/10/2026 | Read Resource Maps and lab network settings; consolidate routing, SG and NACL knowledge. | Draw the browser-to-backend path and a sequence for investigating connection timeouts. |

### Week 3 Achievements:

- Understood the relationship between Regions, Availability Zones, VPCs and subnets and how IP/CIDR ranges divide a network.
- Read route tables using Destination and Target and explained local routes and Internet Gateway connectivity.
- Distinguished public and private subnets by routing and recognised that EC2 Internet connectivity also depends on addresses and network rules.
- Understood stateful inbound/outbound Security Group controls and selected sources/ports for required connections.
- Compared Security Groups and NACLs by scope, Allow/Deny support, rule ordering and stateful/stateless behaviour.
- Read Resource Maps, described the browser-to-backend path and outlined routing/SG/NACL checks for timeouts.
- This week established study and observation foundations for EC2 networking; project network deployment is recorded in its deployment week.
