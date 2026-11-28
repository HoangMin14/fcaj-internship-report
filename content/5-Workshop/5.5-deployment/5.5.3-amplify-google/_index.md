---
title: "Amplify frontend and sign-in integration"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
translationKey: "workshop-5-5-3"
---

### Deployed frontend
The **english-learn-game-FE** Amplify app is managed in **ap-southeast-2 (Sydney)** and connected to GitHub **main** for automatic builds/deployments. The backend and RDS are in **us-east-1**.

Open **Amplify → application → main → Deployment history**. Capture the domain, commit/branch and completed deployment. A new deployment is not needed for a screenshot.

{{< workshop-image file="5.5.3-amplify.png" alt="Amplify deployment from GitHub main" caption="Figure 5.5.3.1. Amplify deployment from GitHub main" >}}

### Frontend, backend and Cognito integration
The HTTPS frontend calls the CloudFront HTTPS API domain. Its origin is included in backend CORS settings. Google sign-in returns to the frontend callback and then uses the code-exchange and sync APIs.

Compare the Amplify deployment domain, Cognito callback/sign-out URLs and the corresponding backend allowlist. Show only non-secret backend settings; do not capture the entire environment file.

{{< workshop-image file="5.5.3-callbacks.png" alt="Matching application domain and sign-in callback" caption="Figure 5.5.3.2. Matching application domain and sign-in callback" >}}

### Product evidence
Open the deployed application and its completed sign-in/callback screens. Use the team's existing Google sign-in screenshots or test records to trace the flow. Configuration images are not a substitute for functional results; missing result images can be collected during normal use or an agreed test session.
