# Developer Self-Service Model

## Goal

Application teams should be able to request common infrastructure without needing deep Terraform expertise. The platform should expose service-level intent and hide repeated implementation details such as encryption, alarms, IAM boundaries, tagging, and log retention.

## Golden Paths

The first catalog items should cover the most common application needs:

- ECS service.
- Lambda function.
- API Gateway endpoint.
- SQS queue.
- SNS topic.
- RDS database.
- DynamoDB table.
- S3 bucket.

Each golden path should include:

- A clear request form or template.
- Required metadata: service name, owner, BU, environment, data classification, cost center.
- Approved defaults.
- Generated pull request.
- Plan output and approval path.
- Runbook link after deployment.

## Developer Experience

The developer should not start by choosing subnets, IAM statements, CloudWatch log groups, and KMS policies. They should start by expressing intent.

Example:

```yaml
service: orders-api
business_unit: bu-a
environment: dev
runtime: ecs
container_port: 8080
desired_count: 1
public: false
dependencies:
  queue: orders-events
  database: orders-postgres
data_classification: internal
```

The platform translates this into approved module calls and environment-specific defaults.

## Self-Service Workflow

1. Developer selects a catalog item.
2. Developer enters service metadata and environment target.
3. Catalog automation generates a pull request in the right repository.
4. Reusable workflow runs plan and policy checks.
5. App owner and BU owner review the change.
6. Apply runs after merge and environment approval.
7. Output values are published as non-secret references, such as DNS name, queue URL, or secret ARN.

## Abstraction Boundaries

Hide:

- State backend setup.
- Provider configuration.
- Required tags.
- Encryption defaults.
- Log retention defaults.
- IAM permission boundary wiring.
- Security monitoring defaults.

Expose:

- Service name.
- Environment.
- Capacity.
- Availability requirements.
- Data classification.
- Network exposure.
- Runtime dependencies.
- Cost ownership.

## Exceptions

Self-service should allow extension, but not bypass. If a team needs a custom pattern, they can request:

- A new platform module feature.
- A BU-specific wrapper module.
- A reviewed escape hatch with policy exception.

Exceptions must have an owner, expiry date, and remediation plan.
