---
title: "Running Spring Boot backend"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
translationKey: "workshop-5-5-1"
---

### Backend deployment
Spring Boot runs on **alphabet-lab-backend-ec2**, port **8080**, through the **alphabet-universe-backend.service** systemd unit. RDS, Cognito, S3 and Polly connections are configured for the deployed environment.

### Service evidence
Use existing operational records or an SSM session the team is already using to inspect service status and startup logs. These read-only commands may be used:
```bash
sudo systemctl status alphabet-universe-backend.service --no-pager
sudo journalctl -u alphabet-universe-backend.service -n 50 --no-pager
```
Capture the service state and relevant application startup lines. Redact personal data and sensitive connection details from logs. Inspection does not require a build, installation or backend restart.

{{< workshop-image file="5.5.1-service.png" alt="Backend running under systemd" caption="Figure 5.5.1.1. Backend running under systemd" >}}

### API contract evidence
Open **/swagger-ui/index.html** through the team's API domain to view Auth, User, Learning, Game, Admin and reporting groups. Inspect **/v3/api-docs** if a schema needs confirmation. Do not include Swagger authorization headers or tokens in screenshots.

{{< workshop-image file="5.5.1-swagger.png" alt="API groups in the deployed backend" caption="Figure 5.5.1.2. API groups in the deployed backend" >}}

### Role in the project
The service image demonstrates the running deployment; Swagger documents the contract integrated by the frontend. Business results and persistence evidence are covered in [5.7.1. Learner and Admin feature evidence]({{< relref "5-Workshop/5.7-validation/5.7.1-end-to-end" >}}).
