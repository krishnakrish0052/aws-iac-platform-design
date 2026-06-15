# Terraform and Terragrunt Design

## Why Both Tools

Terraform should own resource modeling and reusable modules. Terragrunt should own live configuration composition.

Terraform alone can support this platform, but without Terragrunt the repository would either duplicate backend/provider/environment settings everywhere or push too much conditional logic into modules. Terragrunt is useful here because the infrastructure pattern is mostly identical across BUs and environments, but account IDs, regions, tags, CIDRs, budgets, approvals, and capacity settings vary.

## Terragrunt Responsibilities

- Generate backend configuration for each stack.
- Generate provider configuration with the correct account and region.
- Inherit common inputs from root, BU, account, environment, and region files.
- Keep module source references pinned and explicit.
- Run dependency-aware plans and applies where a component depends on another component in the same account.
- Keep the live repository readable by humans.

## Terraform Responsibilities

- Define modules with clear input and output contracts.
- Enforce resource-level defaults, naming, tagging, encryption, logging, and monitoring.
- Keep modules small enough to test and version.
- Avoid environment-specific assumptions inside reusable modules.

## Configuration Hierarchy

Recommended Terragrunt hierarchy:

```text
terragrunt-live/
  root.hcl
  common/
    tags.hcl
    providers.hcl
    backend.hcl
    policies.hcl
  bu/
    bu-a.hcl
    bu-b.hcl
  accounts/
    bu-a-dev.hcl
    bu-a-staging.hcl
    bu-a-prod.hcl
  env/
    dev.hcl
    staging.hcl
    prod.hcl
  regions/
    eu-west-1.hcl
    us-east-1.hcl
  live/
    bu-a/
      dev/
        eu-west-1/
          networking/
            terragrunt.hcl
          security-baseline/
            terragrunt.hcl
          observability/
            terragrunt.hcl
          ecs-service-orders/
            terragrunt.hcl
      staging/
      prod/
```

Each component `terragrunt.hcl` includes the common hierarchy and only declares the module source plus the component-specific inputs.

## DRY Across Business Units

All BUs need the same baseline: networking, logging, monitoring, security baseline, and IAM baseline. Duplication is avoided through:

- Common module APIs for baseline components.
- Shared Terragrunt includes for provider, backend, tags, guardrail inputs, and default alarms.
- BU overlays for values that are legitimately different, such as cost center, CIDR block, allowed regions, and owning groups.
- Component folders that are generated from templates rather than hand-written from scratch.

Example:

```hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

locals {
  bu      = read_terragrunt_config(find_in_parent_folders("bu.hcl"))
  account = read_terragrunt_config(find_in_parent_folders("account.hcl"))
  env     = read_terragrunt_config(find_in_parent_folders("env.hcl"))
}

terraform {
  source = "git::ssh://git@github.com/org/terraform-aws-platform-modules.git//modules/vpc?ref=v2.4.1"
}

inputs = {
  name = "bu-a-dev"
  cidr = local.account.locals.vpc_cidr
  tags = merge(local.bu.locals.tags, local.env.locals.tags)
}
```

## DRY Across Environments

Dev, Staging, and Prod should share the same component graph. Differences should be explicit overlays, not separate module forks.

Common examples:

| Setting | Dev | Staging | Prod |
| --- | --- | --- | --- |
| ECS desired count | 1 | 2 | 3+ |
| RDS instance class | Smaller | Production-like | Production class |
| Backup retention | Short | Medium | Long |
| Deletion protection | Usually false | Usually true | Always true |
| Approval gate | Lightweight | BU approval | BU and platform approval |

The environment file carries these differences:

```hcl
locals {
  environment = "prod"
  deletion_protection = true
  backup_retention_days = 35
  min_capacity = 3
  require_manual_approval = true
}
```

## Module Strategy

Use custom wrapper modules as the default.

The wrapper module can call an official AWS module or a well-maintained community module internally, but the platform-owned wrapper is the API exposed to teams. This gives the organization a stable contract for naming, tagging, encryption, logging, IAM boundaries, alarms, and approved defaults.

Common infrastructure modules:

- VPC and subnet baseline.
- Transit Gateway attachment or BU-owned routing integration.
- Route53 private hosted zones and resolver rules.
- CloudWatch log groups, metrics, alarms, and dashboards.
- GuardDuty, Security Hub, AWS Config, and CloudTrail account baseline.
- IAM baseline, permission boundaries, and GitHub OIDC roles.

Application infrastructure modules:

- ECS service, Lambda, API Gateway, SQS, SNS, RDS, DynamoDB, and S3.
- Standard alarms, logging, encryption, IAM roles, and tagging built into each module.

Sourcing policy:

- Build small custom modules for organization-specific baselines and guardrails.
- Use official Terraform AWS modules when the abstraction is mature and trustworthy.
- Use community modules only behind wrappers and after security review.
- Fork a module only when a required fix cannot be contributed upstream quickly or when ownership risk is unacceptable.

## Module Versioning

Modules use semantic versioning:

- Patch: bug fix or safe default that does not require consumer changes.
- Minor: new backward-compatible input, output, or capability.
- Major: breaking input change, default behavior change, resource replacement risk, or removed output.

Consumers pin exact tags:

```hcl
terraform {
  source = "git::ssh://git@github.com/org/terraform-aws-platform-modules.git//modules/ecs-service?ref=v3.2.0"
}
```

Upgrade process:

1. Platform team releases a module with notes and migration guidance.
2. Automated dependency tooling opens pull requests against non-production environments first.
3. Plans are reviewed for replacements and permission changes.
4. The version is promoted to Staging and then Prod after validation.
5. Deprecated major versions get an end-of-support date.

## State Management

Recommended backend:

- S3 state bucket per AWS account and region.
- DynamoDB lock table per AWS account and region.
- KMS encryption with a customer-managed key.
- Bucket versioning enabled.
- Bucket policy restricted to the deployment role, break-glass role, and read-only audit role.
- CloudTrail data events enabled for state bucket access.

State layout:

```text
s3://tfstate-bu-a-prod-eu-west-1/
  bu-a/prod/eu-west-1/networking/terraform.tfstate
  bu-a/prod/eu-west-1/security-baseline/terraform.tfstate
  bu-a/prod/eu-west-1/observability/terraform.tfstate
  bu-a/prod/eu-west-1/app/orders-service/terraform.tfstate
```

Use one state file per component per environment. This limits blast radius, improves plan speed, and lets teams deploy application components without locking the entire account baseline.

There is no state promotion. Code, module versions, and configuration are promoted. Each environment has its own state because each environment has its own AWS account.
