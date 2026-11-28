---
title: "CloudFront, HTTPS and WAF scope"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
translationKey: "workshop-5-5-2"
---

### Integrated API path
The browser calls the API over HTTPS through CloudFront. The **SignLy** distribution forwards requests to EC2 using **HTTP on port 8080**. Browser-facing HTTPS and the origin protocol are separate connection segments.

Open **CloudFront → Distributions → the API distribution → Origins**. Capture its current origin domain, protocol and port.

{{< workshop-image file="5.5.2-origin.png" alt="CloudFront API origin" caption="Figure 5.5.2.1. CloudFront API origin" >}}

### Cache behavior
The recorded API behavior uses **CachingDisabled** and the **AllViewer** origin request policy. Capture the actual viewer protocol policy, allowed methods, cache policy and origin request policy.

{{< workshop-image file="5.5.2-behavior.png" alt="API behavior with caching disabled" caption="Figure 5.5.2.2. API behavior with caching disabled" >}}

### Current WAF coverage
A Web ACL is associated with CloudFront; recorded protections use **Monitor/Count** mode. Open **WAF → Web ACL/protection pack → Rules / Associated resources / Sampled requests** to capture the association and rule actions.

{{< workshop-image file="5.5.2-waf.png" alt="WAF association and Monitor mode" caption="Figure 5.5.2.3. WAF association and Monitor mode" >}}

### Evidence boundaries
WAF observes requests passing through its associated distribution. The EC2 security group was recorded as allowing **8080 from 0.0.0.0/0**, so direct EC2 access remains outside that WAF coverage. The report records this configuration; Monitor evidence must not be labelled as attack-blocking results.

These screenshots document the current settings. They do not require changing the origin request policy, enabling Block actions or closing a port for the report.
