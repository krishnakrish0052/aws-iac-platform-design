# Repository Strategy

## Options Considered

## Option A: Single Monorepo

All modules, Terragrunt live configuration, workflows, examples, and application infrastructure live in one repository.

Pros:

- Simple discovery for small organizations.
- One pull request can change module code and consuming environments together.
- Centralized CI and policy gates are easy to enforce.

Cons:

- Does not scale cleanly to 50+ Business Units and hundreds of teams.
- CODEOWNERS becomes hard to maintain.
- A high-volume application team can create noise for platform-owned changes.
- Module release boundaries are weak because every change is in the same repository.
- Production access review becomes complex because unrelated environments share one repo.

Best fit: early platform stage, small engineering organization, or a single BU.

## Option B: Multiple Repositories

Every module, workflow, BU live config, and application infrastructure area has its own repository.

Pros:

- Strong ownership boundaries.
- Independent release cadence.
- Smaller blast radius for repository permissions.
- Cleaner audit trail per product or BU.

Cons:

- Harder discovery and onboarding.
- Shared workflow rollout can fragment.
- Cross-repository dependency management becomes a platform product by itself.
- Too many repositories can hide drift in patterns.

Best fit: mature organization with strong tooling and a service catalog already in place.

## Option C: Hybrid Model

Platform-owned repositories define reusable building blocks and central workflows. BU or app teams own their application infrastructure repositories. A limited number of live configuration repositories hold environment composition.

Pros:

- Central platform standards without forcing every team into one monorepo.
- Clear ownership between platform, security, BU DevOps, and app teams.
- Reusable modules can be released with semantic versions.
- Application teams can move at their own pace within guardrails.
- Repository permissions can reflect production responsibility.

Cons:

- Requires good release notes, module upgrade automation, and catalog documentation.
- Requires a consistent workflow contract between repos.
- Platform team must maintain examples and migration guides.

## Recommendation

Use the hybrid model.

The hybrid model is the strongest fit because the platform must support 50+ Business Units, but the infrastructure pattern is largely identical across environments. Centralizing the reusable pieces avoids duplication; decentralizing application ownership avoids turning the platform repo into a bottleneck.

## Proposed Repository Set

| Repository | Purpose | Primary Owner |
| --- | --- | --- |
| `aws-iac-platform-design` | Assessment/design documentation, diagrams, walkthrough material | Platform engineering |
| `terraform-aws-platform-modules` | Versioned reusable Terraform modules and wrapper modules | Platform engineering |
| `terragrunt-live` | Account, BU, environment, and component composition | Platform engineering with BU CODEOWNERS |
| `github-actions-iac-workflows` | Reusable workflows for validate, plan, apply, drift, and release | Platform engineering |
| `account-factory` | Account vending, OU placement, IAM Identity Center groups, bootstrap | Cloud platform |
| `self-service-catalog` | Templates, golden paths, developer request workflows | Platform engineering and developer platform |
| `app-<name>-infra` | Application-specific infrastructure using platform blueprints | Application team |

![Repository structure](../diagrams/repository-structure.png)

## Ownership Model

- Platform engineering owns module APIs, Terragrunt conventions, reusable workflows, and account bootstrap.
- Security owns policy requirements, SCPs, permission boundaries, detective controls, and exception review.
- BU DevOps teams own BU-specific environment configuration and application onboarding.
- Application teams own service-level intent, such as requesting an ECS service, queue, database, or bucket.

CODEOWNERS should reflect this:

- Platform module changes require platform review.
- Security-sensitive module changes require security review.
- Production live configuration requires BU approver and platform approver.
- Application-owned infrastructure requires application owner review and any required environment approval.

## Release Management

Modules are released independently with semantic version tags. Consuming Terragrunt configurations pin exact module versions. A module upgrade is a normal pull request that changes a version reference, shows plan output, and follows the environment promotion path.

Reusable workflows are also versioned. Critical bug fixes can be rolled out by moving a centrally managed workflow tag after testing, but breaking workflow changes require a major version.
