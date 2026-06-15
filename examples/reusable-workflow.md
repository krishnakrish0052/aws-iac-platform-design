# Reusable GitHub Actions Workflow Example

Application and live repositories call platform-owned reusable workflows.

```yaml
name: infrastructure-plan

on:
  pull_request:
    paths:
      - "live/**"
      - "env/**"
      - "catalog.yaml"

jobs:
  plan:
    uses: org/github-actions-iac-workflows/.github/workflows/iac-plan.yml@v2
    with:
      component_path: live/bu-a/dev/eu-west-1/app/orders-service
      environment: dev
      aws_region: eu-west-1
      aws_role_arn: arn:aws:iam::111111111111:role/GithubActionsPlanRole
    permissions:
      id-token: write
      contents: read
      pull-requests: write
```

Production apply uses a protected GitHub environment:

```yaml
name: infrastructure-apply

on:
  workflow_dispatch:
    inputs:
      component_path:
        required: true
        type: string

jobs:
  apply:
    uses: org/github-actions-iac-workflows/.github/workflows/iac-apply.yml@v2
    with:
      component_path: ${{ inputs.component_path }}
      environment: prod
      aws_region: eu-west-1
      aws_role_arn: arn:aws:iam::333333333333:role/GithubActionsApplyRole
    permissions:
      id-token: write
      contents: read
    environment: prod
```

The reusable workflow owns the implementation details:

- Checkout.
- Terraform and Terragrunt setup.
- Provider cache.
- OIDC authentication.
- Plan or apply execution.
- Policy evaluation.
- Pull request comment.
- Artifact upload.
- Failure reporting.
