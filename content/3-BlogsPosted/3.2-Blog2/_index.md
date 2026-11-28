---
title: "Blog 2"
menuTitle: "Claude project memory"
date: "2026-11-28"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
translationKey: "blog-report-3-2"
---

# Mastering AWS with Claude: Why Your AI Needs a Memory

This post explains why a terminal-based AI assistant needs context about an organisation's environment. A Markdown file such as `CLAUDE.md` can record architecture, cloud rules, security standards and verification commands so the team does not have to start its explanation from scratch in every session.

### Key points

- Context files describe Regions, service choices, secret retrieval, code organisation and testing.
- With appropriate access, an AI Agent can help produce application code, infrastructure and tests within one workflow.
- A workflow can use AI to inspect deployment logs, investigate a failure and propose a fix through a pull request.
- Instructions and hooks help guide behaviour; IAM and access controls constrain actual AWS operations.
- The team still reviews, tests and approves changes before merging or deploying to production.

### Illustration

{{< blog-image file="blog-02-claude-memory.png" alt="Claude uses CLAUDE.md to understand project context and assist with AWS work" caption="Figure 3.2.1. Project context memory in a Claude workflow" >}}

### Published post

[Read the post in AWS Study Group VN on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/?multi_permalinks=2351673822264243).

### Explanatory guide

#### 1. Why does AI need project context?

Each organisation makes its own choices about tools, Regions, deployments, naming and permissions. A generic answer can be syntactically valid without fitting the team's environment. Keeping conventions in the repository gives members and AI a common reference.

In Claude Code, `CLAUDE.md` stores written project instructions. Distinguish team-maintained instructions from auto memory, which records learnings during use. Instruction files provide context; they do not guarantee perfect compliance with every rule. [Claude Code: Project memory](https://code.claude.com/docs/en/memory).

#### 2. What belongs in a context file?

| Information | What to record |
|---|---|
| Cloud environment | Regions for each environment, services in use, and development/staging/production distinctions |
| Architecture | Directory structure, key components, API contracts and agreed technical decisions |
| Identity and permissions | IAM role usage, access scope, secret sources and permitted resources |
| Development standards | Languages, infrastructure tools, naming, build/test commands and review criteria |
| Operations | Log locations, troubleshooting procedures and actions requiring approval |

Keep the content concrete, concise and aligned with the repository. Passwords and secret keys do not belong in context files.

#### 3. Supporting feature development

The post uses an image-processing worker triggered by uploads as an example. A request can describe the event source, processing behaviour, output destination and expected tests. The AI uses existing context to propose application code, an AWS CDK stack and matching tests.

This illustrates a development workflow rather than claiming that the team has deployed that worker. Engineers verify IAM permissions, component integration and test results before accepting generated code.

#### 4. Supporting deployment investigations

A proposed workflow can follow these steps:

1. A pipeline detects a failed deployment.
2. An investigation job checks out the correct source revision and uses a temporary AWS identity with suitable read access.
3. The AI reads relevant CloudFormation stack events and CloudWatch logs.
4. It summarises an evidence-based cause, such as missing configuration or denied permissions.
5. A proposed fix is submitted as a pull request with an explanation and verification results.
6. An engineer reviews it and decides what happens next.

Claude Code integrates with GitHub Actions; the configured workflow and permissions determine its capabilities. The investigation sequence above is an application pattern discussed in the post. [Claude Code: GitHub Actions](https://code.claude.com/docs/en/github-actions).

#### 5. Earlier security checks

Pre-tool hooks can inspect parameters or reject inappropriate operations. They provide early feedback in the terminal but should work alongside tool permissions, runtime isolation and IAM. Simple command-string matching does not cover every way to perform an action. [Claude Code: Hooks](https://code.claude.com/docs/en/hooks).

When AI needs AWS data for an investigation, use a role and temporary credentials scoped to that task. Permission to read logs does not imply permission to change IAM, delete data or deploy production. [AWS: IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html).

#### 6. Chatbots and terminal agents

| Aspect | A chatbot receiving only pasted content | An agent with repository/tool access |
|---|---|---|
| Context | Uses information supplied in the conversation | Can read instructions and source within its access scope |
| Actions | Suggests content for the user to apply | Can edit files, execute commands and test according to its configuration |
| Troubleshooting | The user supplies logs | Can retrieve logs through permitted tools or APIs |
| Verification | The user applies and checks suggestions | Can help execute checks; results still require review |

The distinction depends on enabled tools and permissions rather than whether the interface is in a browser or terminal.

### Takeaways

Project context makes suggestions more relevant, tool permissions and IAM constrain actions, and review/testing help verify results. These elements work together when using AI for Cloud/DevOps tasks.
