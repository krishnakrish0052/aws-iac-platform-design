# Terragrunt Layout Example

```text
terragrunt-live/
  root.hcl
  common/
    backend.hcl
    providers.hcl
    tags.hcl
  bu/
    bu-a.hcl
  accounts/
    bu-a-dev.hcl
  env/
    dev.hcl
  regions/
    eu-west-1.hcl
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
          app/
            orders-service/
              terragrunt.hcl
```

## Root Configuration

```hcl
locals {
  bu      = read_terragrunt_config(find_in_parent_folders("bu.hcl"))
  account = read_terragrunt_config(find_in_parent_folders("account.hcl"))
  env     = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  region  = read_terragrunt_config(find_in_parent_folders("region.hcl"))
}

remote_state {
  backend = "s3"
  config = {
    bucket         = "tfstate-${local.account.locals.account_name}-${local.region.locals.aws_region}"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = local.region.locals.aws_region
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = "${local.region.locals.aws_region}"

  default_tags {
    tags = {
      BusinessUnit = "${local.bu.locals.business_unit}"
      Environment  = "${local.env.locals.environment}"
      ManagedBy    = "terraform"
      CostCenter   = "${local.bu.locals.cost_center}"
    }
  }
}
EOF
}
```

## Environment Overlay

```hcl
locals {
  environment = "dev"
  deletion_protection = false
  backup_retention_days = 7
  min_capacity = 1
  require_manual_approval = false
}
```

## Component Configuration

```hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

locals {
  env = read_terragrunt_config(find_in_parent_folders("env.hcl"))
}

terraform {
  source = "git::ssh://git@github.com/org/terraform-aws-platform-modules.git//modules/ecs-service?ref=v3.2.0"
}

dependency "networking" {
  config_path = "../../networking"
}

inputs = {
  service_name  = "orders-service"
  cluster_name  = "shared-apps"
  subnet_ids    = dependency.networking.outputs.private_subnet_ids
  desired_count = local.env.locals.min_capacity

  container = {
    image = "123456789012.dkr.ecr.eu-west-1.amazonaws.com/orders:1.8.4"
    port  = 8080
  }
}
```
