# Developer Request Examples

These examples show the self-service intent a developer should provide. The platform turns the request into Terragrunt configuration that calls approved modules.

## ECS Service

```yaml
kind: ecs-service
name: orders-api
business_unit: bu-a
environment: dev
owner: team-orders
data_classification: internal
container:
  image: orders-api
  port: 8080
capacity:
  desired_count: 1
network:
  public: false
dependencies:
  queues:
    - orders-events
  database: orders-postgres
```

## Lambda Function

```yaml
kind: lambda-function
name: invoice-worker
business_unit: bu-a
environment: staging
owner: team-billing
runtime: python3.12
timeout_seconds: 30
memory_mb: 512
event_sources:
  - type: sqs
    name: invoice-events
```

## SQS Queue

```yaml
kind: sqs-queue
name: orders-events
business_unit: bu-a
environment: prod
owner: team-orders
message_retention_days: 7
dead_letter_queue: true
encryption: kms
alarms:
  oldest_message_age_seconds: 300
```

## RDS Database

```yaml
kind: rds-database
name: orders-postgres
business_unit: bu-a
environment: prod
owner: team-orders
engine: postgres
version: "16"
multi_az: true
storage_gb: 200
backup_retention_days: 35
deletion_protection: true
```

## S3 Bucket

```yaml
kind: s3-bucket
name: orders-documents
business_unit: bu-a
environment: prod
owner: team-orders
data_classification: confidential
public_access: false
versioning: true
lifecycle:
  transition_to_ia_days: 90
  expiration_days: 2555
```
