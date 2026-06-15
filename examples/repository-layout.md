# Proposed Repository Layout

This is the proposed enterprise repository model, not the folder layout of this assessment repository.

```text
github.com/org/
  aws-iac-platform-design/
    README.md
    docs/
    diagrams/
    examples/

  terraform-aws-platform-modules/
    modules/
      account-baseline/
      vpc/
      transit-gateway/
      route53-zone/
      guardduty-baseline/
      securityhub-baseline/
      cloudwatch-baseline/
      iam-baseline/
      ecs-service/
      lambda-function/
      api-gateway/
      sqs-queue/
      sns-topic/
      rds-instance/
      dynamodb-table/
      s3-bucket/
    examples/
    tests/
    docs/

  terragrunt-live/
    root.hcl
    common/
    bu/
    accounts/
    env/
    regions/
    live/
      bu-a/
        dev/
        staging/
        prod/
      bu-b/
      bu-c/

  github-actions-iac-workflows/
    .github/
      workflows/
        iac-validate.yml
        iac-plan.yml
        iac-apply.yml
        iac-drift.yml
        module-release.yml

  account-factory/
    requests/
    modules/
    workflows/
    docs/

  self-service-catalog/
    templates/
      ecs-service/
      lambda-function/
      sqs-queue/
      rds-database/
      s3-bucket/
    scaffolding/
    docs/

  app-orders-infra/
    catalog.yaml
    env/
      dev/
      staging/
      prod/
```

## Promotion Example

```text
Module release:
  terraform-aws-platform-modules/modules/ecs-service -> tag v3.2.0

Dev adoption:
  terragrunt-live/live/bu-a/dev/eu-west-1/app/orders-service/terragrunt.hcl
    source ref = v3.2.0

Staging adoption:
  same module ref after Dev validation

Prod adoption:
  same module ref after Staging validation and production approval
```
