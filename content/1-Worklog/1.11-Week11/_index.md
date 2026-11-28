---
title: "Week 11 — Supabase-to-RDS migration — Monday update"
date: 2026-11-25
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
translationKey: "worklog-week-11"
---

**Updated through:** Monday, **23 November 2026**.

### Week 11 Objectives:

- Begin migrating the PostgreSQL database from Supabase to Amazon RDS for PostgreSQL.
- Define the backup, data transfer and backend verification process for the database change.

### Tasks during this week:

| Day | Date | Project activity | Outcome |
|---|---|---|---|
| Monday | 23/11/2026 | Begin the **Supabase PostgreSQL → Amazon RDS for PostgreSQL** migration; review backup and dump/restore procedures, private subnet, Security Group and TLS requirements; prepare schema, data and backend connection checks | Started the database migration and identified the implementation sequence, verification approach and recovery plan |

### Week 11 Achievements:

**As of Monday, 23 November 2026:**

- Began migrating the Alphabet Universe database from Supabase to Amazon RDS for PostgreSQL.
- Understood the migration sequence: back up PostgreSQL, prepare RDS, dump/restore the data and verify backend operations.
- Identified EC2-to-RDS connection requirements, including private subnets, Security Groups and TLS.
- Prepared the approach for checking the schema, data and APIs after migration, with a recovery plan for failures.
- Prepared the approach for updating the architecture diagram to show Amazon RDS in place of Supabase.

**Status:** Migration is in progress.
