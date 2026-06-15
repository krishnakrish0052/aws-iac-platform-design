# AWS IaC Platform Design

Design submission for an enterprise Infrastructure as Code platform using Terraform, Terragrunt, GitHub Actions, and AWS multi-account governance.

The goal is to give DevOps engineers and application teams a safe self-service path to provision AWS infrastructure across many Business Units without copying platform code into every account. The design assumes 50+ Business Units, three accounts per BU, and a shared-nothing runtime model where each BU owns its own Dev, Staging, and Prod account blast radius.

## Walkthrough Summary

My recommendation is a hybrid repository model:

- Central platform repositories own reusable Terraform modules, Terragrunt live patterns, GitHub Actions workflows, account bootstrap, policy guardrails, and documentation.
- Application teams own service-level infrastructure definitions in their application or app-infra repositories.
- Business Unit environment state is isolated by AWS account, component, and environment. Code moves through Git and version tags; Terraform state never moves between environments.

The platform opinion is simple: keep common infrastructure boring and centrally governed, keep application infrastructure self-service, and keep runtime isolation strict enough that a mistake in one BU cannot become a platform-wide incident.

## Required Deliverables

| Deliverable | Location |
| --- | --- |
| High-level architecture diagram | [diagrams/platform-architecture.png](diagrams/platform-architecture.png) |
| Repository strategy and layout | [docs/repository-strategy.md](docs/repository-strategy.md), [examples/repository-layout.md](examples/repository-layout.md) |
| Terraform and Terragrunt design | [docs/terraform-terragrunt-design.md](docs/terraform-terragrunt-design.md), [examples/terragrunt-layout.md](examples/terragrunt-layout.md) |
| Deployment workflow | [docs/deployment-workflow.md](docs/deployment-workflow.md), [examples/reusable-workflow.md](examples/reusable-workflow.md) |
| Security model | [docs/security-model.md](docs/security-model.md) |
| Operational model | [docs/operational-model.md](docs/operational-model.md) |
| Self-service model | [docs/self-service-model.md](docs/self-service-model.md), [examples/developer-requests.md](examples/developer-requests.md) |

## Design Principles

1. Account isolation is the primary blast-radius boundary.
2. Reusable modules are productized APIs, not shared copy-paste snippets.
3. Terragrunt is used for hierarchy, inheritance, remote state, provider generation, and environment overlays.
4. GitHub Actions uses OIDC federation into AWS. No static AWS access keys are stored in GitHub.
5. Every production change starts with a reviewed plan, and every emergency change is reconciled back into code.
6. Developers consume golden paths through templates and service blueprints, not raw platform internals.
7. Governance is layered: organization guardrails, CI policy checks, IAM boundaries, runtime detection, and drift reporting.

## Recommended Architecture

The design separates the platform into five concerns:

- **Platform control plane**: GitHub repositories, reusable workflows, module registry, account factory automation, and self-service catalog.
- **AWS organization governance**: OUs, SCPs, Control Tower or Account Factory, CloudTrail, AWS Config, GuardDuty, Security Hub, IAM Identity Center, and central audit/log accounts.
- **BU account baseline**: networking, state backend, logging, monitoring, security services, IAM baseline, budget alarms, and deployment roles.
- **Application stacks**: ECS, Lambda, API Gateway, SQS, SNS, RDS, DynamoDB, S3, and application-specific extensions.
- **Operations**: module lifecycle, scheduled drift scans, break-glass access, incident tracking, and post-incident reconciliation.

See [docs/architecture.md](docs/architecture.md) for the full architecture narrative.

## Short Decision Record

| Topic | Decision |
| --- | --- |
| Repository strategy | Hybrid model with central platform repos and team-owned app-infra repos |
| Terraform orchestration | Terraform for modules, Terragrunt for live configuration and DRY inheritance |
| Module sourcing | Prefer custom wrapper modules over official AWS/community modules; fork only when ownership is required |
| Versioning | Semantic versioning with pinned module versions and staged rollout |
| State backend | S3 state bucket and DynamoDB lock table per AWS account, encrypted and access-controlled |
| State split | One state per component per account and region |
| Secrets | Secrets live in AWS Secrets Manager or SSM Parameter Store; GitHub stores only non-secret IDs and environment metadata |
| AWS auth | GitHub OIDC into environment-scoped IAM roles with least privilege and approvals |
| Account onboarding | Control Tower Account Factory or Organizations automation, followed by baseline bootstrap |
| Production control | PR review, plan artifact review, GitHub environment approvals, and scoped apply roles |
| Drift | Scheduled read-only plans, reporting, ticket creation, and code-first remediation |
| Self-service | Catalog templates and golden path modules for common application infrastructure |

## 30 Minute Walkthrough

1. Start with the architecture diagram and explain the separation of platform, organization governance, BU accounts, and application teams.
2. Walk through the repository strategy and why the hybrid model scales better than a single monorepo for 50+ BUs.
3. Explain Terragrunt inheritance using the sample folder layout.
4. Discuss state, secrets, and OIDC authentication as the main security controls.
5. Walk through pull request to production deployment.
6. Close with day-2 operations: module upgrades, emergency changes, drift, and developer self-service.
