# Operational Model

## Module Lifecycle

Platform modules are operated as products.

Lifecycle:

1. Design module interface and ownership.
2. Add tests, examples, and documentation.
3. Release with semantic version tag.
4. Publish changelog and migration notes.
5. Roll out first to sandbox or Dev accounts.
6. Promote to Staging and Prod through normal plan/apply workflow.
7. Monitor support window and deprecate old major versions.

Each module should define:

- Inputs and defaults.
- Outputs consumed by other components.
- Security posture.
- Known replacement risks.
- Minimum supported Terraform and provider versions.
- Upgrade notes.

## Version Management

Business Units consume pinned module versions. The platform team should provide upgrade automation that opens pull requests when a new compatible module version is available.

Upgrade rules:

- Patch upgrades can be proposed broadly after validation.
- Minor upgrades are opt-in but encouraged.
- Major upgrades require migration notes and planned adoption.
- Emergency security fixes can be accelerated, but still use plan/apply review.

## Account Provisioning

New BU onboarding should be automated through Control Tower Account Factory or an AWS Organizations account vending pipeline.

Onboarding workflow:

1. BU submits account request with owner, cost center, data classification, regions, and environments.
2. Account Factory creates Dev, Staging, and Prod accounts under the correct OU.
3. IAM Identity Center groups and break-glass groups are mapped.
4. Baseline bootstrap deploys state backend, OIDC roles, logging, monitoring, security services, and budgets.
5. Terragrunt live paths are generated from templates.
6. Initial plans are reviewed by platform, security, and BU owners.
7. BU receives catalog access and onboarding documentation.

## Emergency Changes

Manual production changes are not the normal path, but the platform must support controlled emergency operations.

Process:

1. Incident commander declares emergency change need.
2. Engineer requests time-bound break-glass access.
3. Approval is recorded in the incident system.
4. Access is granted through IAM Identity Center or privileged access management with MFA.
5. Engineer performs the minimum manual change needed to restore service.
6. CloudTrail, session logs, and ticket notes capture the action.
7. Within the agreed SLA, the owning team opens a reconciliation pull request.
8. Terraform plan confirms whether code now matches reality or whether state import/move is required.
9. Platform reviews any state operation before execution.
10. Break-glass access is revoked and the incident review captures follow-up actions.

Manual changes without reconciliation are treated as drift and reported.

## Drift Detection

Drift detection runs on a schedule and on demand:

- Daily for production critical components.
- Weekly for lower-risk development components.
- On demand after incidents or AWS console changes.

The `iac-drift` workflow uses the read-only drift role and runs `terraform plan -detailed-exitcode` through Terragrunt.

Reporting:

- No drift: record successful check.
- Drift detected: open issue or ticket with owning team, component path, plan summary, and severity.
- Destructive drift: page or escalate based on service criticality.

Remediation order:

1. If manual change was valid, update code and apply.
2. If manual change was invalid, revert through Terraform.
3. If state is wrong but resources are correct, perform reviewed state import/move.
4. If module behavior caused drift, fix module and release a new version.

## Support Model

The platform team owns the platform contract, not every application deployment. BU DevOps teams are first line for BU-owned configuration and application teams are first line for service intent.

Escalation:

- Application team: service-level request or runtime issue.
- BU DevOps: environment configuration, BU-specific networking, capacity, and ownership.
- Platform engineering: module defects, workflow defects, account baseline, state backend, OIDC, Terragrunt conventions.
- Security: policy exceptions, emergency access, audit findings, and sensitive IAM changes.
