# Deployment Workflow

## Workflow Goals

The deployment workflow should make safe changes routine and unsafe changes visible. Every infrastructure change should produce a reviewable plan, run policy checks, and apply only through an approved role in the target AWS account.

## Pull Request Flow

1. Developer creates or updates infrastructure using a catalog template, Terragrunt component, or app-infra repository.
2. Pull request triggers reusable `iac-plan` workflow.
3. Workflow runs formatting, validation, static checks, provider/module dependency checks, and policy checks.
4. Workflow authenticates to AWS using GitHub OIDC and assumes the target plan role.
5. Terragrunt runs `plan` for the changed component or dependency group.
6. Plan summary is posted to the pull request and the full plan is stored as an artifact.
7. Required reviewers approve the pull request.
8. Merge to the environment branch or protected main path triggers `iac-apply`.
9. GitHub environment protection enforces manual approval for Staging and Prod.
10. Apply role executes the exact reviewed component scope.

## Workflow Set

Use a small number of reusable workflows:

| Workflow | Purpose |
| --- | --- |
| `iac-validate.yml` | Format, validate, lint, module source checks, documentation checks |
| `iac-plan.yml` | OIDC auth, Terragrunt plan, plan summary, policy evaluation |
| `iac-apply.yml` | Environment approval, OIDC auth, scoped Terragrunt apply |
| `iac-drift.yml` | Scheduled read-only plan and drift reporting |
| `module-release.yml` | Module test, version tag, changelog, release notes |

Application repos call these workflows instead of owning their own deployment logic.

## Promotion Model

Promotion is version and configuration based:

- Dev validates the module version and service intent.
- Staging validates production-like settings and integration behavior.
- Prod consumes the same module version after plan review and approval.

The platform should not copy Terraform state between environments. Promotion is done by changing Git references and environment configuration.

## Approval Model

| Environment | Required approval |
| --- | --- |
| Dev | Code owner or team approval |
| Staging | BU DevOps approval |
| Prod | BU owner and platform approval; security approval for sensitive changes |

Sensitive changes include IAM permission expansion, public network exposure, disabled encryption, state backend changes, deletion of protected resources, and changes to audit/security services.

## Plan Review

Plans should be readable by humans:

- Show create/update/delete counts.
- Highlight replacements.
- Highlight IAM policy changes.
- Highlight public exposure changes.
- Highlight database, queue, bucket, and KMS changes.
- Link to full plan artifact.

The workflow should fail if the plan includes known disallowed patterns, such as public S3 buckets, unencrypted storage, disabled log retention, or deployment outside approved regions.

## Branching Model

For the live repository, use `main` as the source of truth and paths for environments. Use CODEOWNERS and GitHub environments for control rather than long-lived environment branches.

For application repos, a trunk-based model is preferred. Infrastructure changes are merged after successful plan and then deployed through environment-specific approvals.

## Failure Handling

- Failed plan: developer fixes code before review.
- Failed policy: platform or security reviews whether the policy is correct or the request needs an exception.
- Failed apply: workflow captures logs, opens an incident or issue if production is affected, and blocks further promotion until resolved.
- Partial apply: owning team reconciles state and resources before rerunning. Manual state operations require platform approval.
