---
title: "Learner and Admin feature evidence"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
translationKey: "workshop-5-7-1"
---

### Completed learning screen
Open the deployed application using a team demonstration account and an existing topic. Capture vocabulary, image, meaning, audio control and the displayed progress state. Use the product's existing content and data.

{{< workshop-image file="5.7.1-learning.png" alt="Product learning screen" caption="Figure 5.7.1.1. Product learning screen" >}}

### Game and session history
The product includes CHECKPOINT, FREE_PLAY and REVIEW modes. Use an existing session/history view to demonstrate letter-order questions, results, attempts and the session's scoring behavior. Capture the session identifier and enough context for comparison, with personal data redacted.

{{< workshop-image file="5.7.1-game-history.png" alt="Existing game session and saved result" caption="Figure 5.7.1.2. Existing game session and saved result" >}}

### RDS data comparison
For an existing session, inspect its **game_sessions** record and related **session_attempts** through a view or read-only SELECT. Match the same sessionId shown in the UI. Include corresponding **weekly_scores** and **user_progress** records when demonstrating weekly points or progress.

{{< workshop-image file="5.7.1-rds-data.png" alt="RDS data matching the displayed session" caption="Figure 5.7.1.3. RDS data matching the displayed session" >}}

Use one consistent real example. A new session, resubmitted answer or extra points are not needed for screenshots.

### Admin features and audit
Open configuration management and audit history. Use an existing Admin change to capture the config key, before/after values, actor and time, then compare it with **game_config_audits**. Redact identity information before sharing.

{{< workshop-image file="5.7.1-admin-audit.png" alt="Admin configuration change history" caption="Figure 5.7.1.4. Admin configuration change history" >}}

### Recording outcomes
For each image, identify the demonstration role, topic/session or audit used for comparison and the displayed result. Mark evidence as available only when the real screenshot/record has been added.
