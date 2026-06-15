# Platform Architecture

## Objective

The platform enables teams to provision AWS infrastructure consistently across many Business Units while preserving strong account-level isolation. Each environment is a separate AWS account. Common controls are centrally defined, but runtime infrastructure is deployed into the owning BU account so one BU does not depend on another BU's state, network, IAM roles, or deployment pipeline.

## High-Level Flow

1. A developer or DevOps engineer opens a pull request against an application infrastructure repository or the Terragrunt live repository.
2. GitHub Actions runs formatting, validation, policy checks, and a Terraform plan through reusable workflows owned by the platform team.
3. The workflow authenticates to the target AWS account through GitHub OIDC and assumes a scoped deployment role.
4. Terragrunt resolves the account, region, environment, component, backend, providers, and inherited variables.
5. Terraform consumes versioned platform modules and writes state to the target account's S3 backend with DynamoDB locking.
6. Plans are reviewed in pull requests. Applies require environment-specific approval, with production approval separated from development.
7. Drift detection and emergency reconciliation feed findings back into Git so the repository remains the source of truth.

![Platform architecture](../diagrams/platform-architecture.png)

## Core Components

| Component | Responsibility | Owner |
| --- | --- | --- |
| Platform documentation repository | Design, onboarding, examples, operating model | Platform engineering |
| Module repositories | Versioned Terraform modules and wrapper modules | Platform engineering, security review |
| Terragrunt live repository | BU/account/environment composition and promotion metadata | Platform engineering with BU maintainers |
| Reusable workflow repository | Shared GitHub Actions workflows for plan, apply, drift, and release | Platform engineering |
| Self-service catalog | Golden paths for common workload patterns | Platform engineering and app platform teams |
| AWS Organization | OU structure, SCPs, account lifecycle, audit controls | Cloud platform and security |
| BU accounts | Dev, Staging, Prod infrastructure and application stacks | BU teams with platform guardrails |

## AWS Organization Model

The existing organization has one AWS account per environment per Business Unit:

```text
XYZ Organization
  Business Unit A
    Dev Account
    Staging Account
    Prod Account
  Business Unit B
    Dev Account
    Staging Account
    Prod Account
  Business Unit C
    Dev Account
    Staging Account
    Prod Account
```

I would map this into OUs by BU and environment sensitivity:

```text
Root
  Security
    Audit
    Log Archive
  Sandbox
  Platform
    Tooling
    Shared Services
  Workloads
    BU-A
      Dev
      Staging
      Prod
    BU-B
      Dev
      Staging
      Prod
```

The exact OU shape can be adjusted to match company policy, but the important point is that controls are applied at the right level:

- Root-level SCPs block dangerous global actions, such as disabling CloudTrail or leaving the organization.
- Production OU SCPs enforce stronger restrictions than development.
- BU OUs can carry budget, region, and service constraints where required.
- Security accounts aggregate findings without becoming deployment dependencies for workload accounts.

## Shared-Nothing Interpretation

Shared-nothing does not mean every team writes its own platform. It means each BU has independent runtime blast radius:

- No BU reads another BU's Terraform state.
- No BU deploy role can assume roles in another BU account.
- No shared VPC is required for application workloads.
- No shared CI state is required to apply infrastructure.
- Common code is shared through versioned modules and workflows, not shared mutable runtime infrastructure.

Where central services are needed, such as audit logging or security aggregation, they are organization-level controls with narrow write-only or read-only integration.

## Account Baseline

Each account is bootstrapped with the same baseline:

- S3 state bucket with versioning, SSE-KMS encryption, lifecycle policy, and access logging.
- DynamoDB lock table or Terraform native locking if the organization standardizes on a supported alternative.
- GitHub OIDC deploy roles for plan, apply, and drift detection.
- IAM permission boundaries for application roles.
- CloudTrail, AWS Config, GuardDuty, Security Hub, CloudWatch alarms, and baseline log retention.
- VPC, subnets, route tables, endpoints, DNS, and optional BU-owned transit connectivity.
- Budget alarms and tagging enforcement.

The baseline is deployed through platform-owned code and is versioned like any other module stack.

## Application Stack Model

Application infrastructure is composed from golden path modules:

- ECS service with ALB, service autoscaling, logs, IAM task role, and deployment alarms.
- Lambda function with IAM role, log retention, tracing, event sources, and environment parameter references.
- API Gateway with authorizers, access logs, throttling, and WAF integration.
- SQS or SNS with encryption, dead-letter policy, and alarms.
- RDS with subnet group, parameter group, backups, secrets rotation, and monitoring.
- DynamoDB with encryption, point-in-time recovery, and alarms.
- S3 with encryption, public access block, lifecycle, ownership controls, and access logging.

Teams can still extend these patterns, but the default path makes the secure implementation easier than the custom implementation.
