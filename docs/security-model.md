# Security Model

## Authentication

GitHub Actions authenticates to AWS through OIDC federation. No long-lived AWS access keys are stored in GitHub.

Each AWS account has separate IAM roles:

- `GithubActionsPlanRole`: read-only plus enough permissions to run Terraform plan.
- `GithubActionsApplyRole`: write permissions scoped to approved services and resource patterns.
- `GithubActionsDriftRole`: read-only drift detection.
- `BreakGlassAdminRole`: emergency access with strong controls.

Trust policies bind the role to specific GitHub repositories, branches, environments, and workflow subjects.

Example trust condition pattern:

```json
{
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
  },
  "StringLike": {
    "token.actions.githubusercontent.com:sub": [
      "repo:org/terragrunt-live:environment:prod",
      "repo:org/app-orders-infra:environment:prod"
    ]
  }
}
```

## Authorization

Permissions are scoped by:

- AWS account boundary: Dev, Staging, and Prod have separate roles.
- GitHub environment: production applies require protected environment approval.
- IAM policy: deployment roles can manage only approved services and tagged resources.
- Permission boundary: application-created IAM roles cannot exceed platform-approved permissions.
- SCP: organization-level deny controls prevent dangerous bypasses.

Production roles should not be assumable from development workflows. Dev workflows should not have access to production state buckets, KMS keys, secrets, or deployment roles.

## Secret Management

Secrets should live in AWS, not in GitHub.

Recommended locations:

- GitHub Secrets should not be the system of record for cloud or application secrets. Use GitHub repository variables for non-secret metadata such as role ARNs, account IDs, and regions. Use GitHub Secrets only for exceptional non-AWS integrations that cannot use OIDC or a native secret manager.
- AWS Secrets Manager for credentials that require rotation, such as database passwords and third-party API secrets.
- SSM Parameter Store for non-secret configuration and low-sensitivity encrypted parameters.
- AWS KMS for encryption keys and access separation.
- Vault only if the company already operates it as a central enterprise control plane.

GitHub should store only:

- Non-secret account metadata.
- Role ARNs.
- Environment names.
- Repository settings.

Secret injection pattern:

1. Terraform creates or references a secret container.
2. Application runtime receives the secret ARN or parameter name.
3. The workload IAM role reads the secret directly at runtime.
4. Rotation is handled by Secrets Manager rotation or the owning secret process.

Terraform should not read secret values unless absolutely required. State files must not contain plaintext secrets.

## Governance Controls

Preventive controls:

- SCPs for root-user restrictions, region restrictions, CloudTrail protection, Config protection, and IAM guardrails.
- Permission boundaries for application roles.
- KMS encryption required for state and data stores.
- Public access blocks for S3 by default.
- Required tags for owner, BU, environment, cost center, data classification, and service.

Detective controls:

- AWS Config rules and conformance packs.
- GuardDuty findings aggregated to the security account.
- Security Hub standards.
- CloudTrail organization trail.
- Access Analyzer for public and cross-account exposure.
- Scheduled drift plans.

Responsive controls:

- Security issue routing to the owning BU.
- Emergency access audit review.
- Terraform reconciliation pull request after manual change.
- Exception register with owner and expiry date.

## State Security

Terraform state is sensitive infrastructure data.

Controls:

- State bucket per account and region.
- SSE-KMS encryption with key policy restricted to deployment and audit roles.
- Versioning enabled.
- Public access block enabled.
- Bucket policy denies non-TLS access.
- Bucket policy denies access outside approved roles.
- CloudTrail data events enabled.
- DynamoDB lock table with least-privilege access.

State files are not copied between accounts, downloaded into pull request comments, or attached to issues.
