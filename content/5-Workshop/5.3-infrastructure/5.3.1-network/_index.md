---
title: "VPC, subnets, routing and Security Groups"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
translationKey: "workshop-5-3-1"
---

### Implemented configuration
**alphabet-lab-vpc** uses **10.20.0.0/16**. The backend public subnet is **10.20.1.0/24**. The DB subnet group covers **10.20.11.0/24** and **10.20.13.0/24** in two AZs. EC2-to-RDS communication uses local VPC routing.

{{< workshop-image file="5.3.1-vpc-map.png" alt="Existing VPC and subnets" caption="Figure 5.3.1.1. Existing VPC and subnets" >}}

### Routing evidence
Route table **alphabet-lab-public-rt** (`rtb-0ce5ea8f37411563e`) is associated with subnet **alphabet-lab-public-a** (`subnet-014548b8caf45704a`). The team verified three **Active** routes:

| Destination | Target |
|---|---|
| `10.20.0.0/16` | `local` |
| `0.0.0.0/0` | `igw-05cdafdf3f08caf9a` |
| `pl-63a5400a` — S3 prefix list | `vpce-01b53ae0f9f90ca02` |

Open **VPC → Route tables → alphabet-lab-public-rt → Routes** to capture these routes and their current status. Keep the Internet Gateway route in place.

{{< workshop-image file="5.3.1-routes.png" alt="Public route table with S3 Gateway Endpoint route" caption="Figure 5.3.1.2. Routes in alphabet-lab-public-rt" >}}

### Connectivity evidence
Inspect backend/RDS **Security Groups → Inbound rules**, recording actual sources and ports. The recorded backend configuration allows **TCP 8080 from 0.0.0.0/0** without SSH 22. RDS uses **5432**; capture its actual authorised source.

{{< workshop-image file="5.3.1-security-groups.png" alt="Actual inbound rules" caption="Figure 5.3.1.3. Actual inbound rules" >}}

### S3 Gateway Endpoint

On **30 November 2026**, the team created **alphabet-lab-s3-gateway**, ID `vpce-01b53ae0f9f90ca02`, in **alphabet-lab-vpc**. It uses service `com.amazonaws.us-east-1.s3`, type **Gateway**, status **Available** (**Disponible** in the French console), the **Full access** endpoint policy, and an association with **alphabet-lab-public-rt**. Existing IAM and bucket policies still control S3 permissions.

The S3 prefix-list route sends EC2 connections to S3 in the same Region through the gateway endpoint. No NAT Gateway is required for this path, and the gateway endpoint has no additional usage charge; S3 storage and request charges still apply. Browsers continue to retrieve images/audio directly using presigned URLs.

The team uploaded a topic image through Admin/backend and confirmed that the new object `topic-images/41a65432-b3c3-4563-93d2-9d389884ccf5.jpg`, modified at **15:41:44 on 30 November 2026 (UTC+7)**, contained the selected image. This verifies the upload and object content; it does not replace website image-display or audio-playback tests.

Open **VPC → Endpoints → alphabet-lab-s3-gateway → Details** and capture its name, ID, service, Gateway type, VPC and current status.

{{< workshop-image file="5.3.1-s3-vpc-endpoint.png" alt="S3 Gateway Endpoint in alphabet-lab-vpc" caption="Figure 5.3.1.4. S3 Gateway Endpoint alphabet-lab-s3-gateway." >}}

### Project role
The public subnet supports the API origin and EC2 egress; the database remains private. Preserve any existing direct-8080 path in the diagram/report and describe WAF's actual coverage.
