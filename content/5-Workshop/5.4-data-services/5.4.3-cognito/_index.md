---
title: "Cognito and Google sign-in"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
translationKey: "workshop-5-4-3"
---

### Implemented identity
Cognito User Pools manages authentication. The application supports email/password sign-in and Google federation through Cognito. The backend validates access JWTs; application roles **learner/admin** and **ACTIVE/BLOCKED** status are stored in the local users table.

### App Client and OAuth
Open **Cognito → User pools → App clients → the project's App Client**. Inspect managed-login/Hosted UI settings: callback URLs, sign-out URLs, authorization code grant and configured scopes. Compare the deployed Amplify domain with the frontend callback and the backend allowlist in a redacted configuration record.

{{< workshop-image file="5.4.3-app-client.png" alt="Project App Client and OAuth settings" caption="Figure 5.4.3.1. Project App Client and OAuth settings" >}}

### Google identity provider
Open **Social and external providers / Identity providers → Google** to capture the provider and attribute mapping, together with its association with the App Client. Redact client secrets and other sensitive values.

{{< workshop-image file="5.4.3-google-provider.png" alt="Configured Google identity provider" caption="Figure 5.4.3.2. Configured Google identity provider" >}}

### Project flow
The browser redirects through Cognito and Google, then receives an authorization code at the callback. The frontend sends the code, redirectUri and PKCE codeVerifier to **POST /api/auth/google**, where the backend exchanges them with Cognito. The frontend uses the access token for **POST /api/auth/sync** and subsequent protected APIs.

Configuration screenshots record the existing integration; creating another User Pool, App Client or Google OAuth client is unnecessary.
