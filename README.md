# Node.js App on Amazon ECS Fargate with Terraform

Terraform configuration that runs a containerized Node.js app on Amazon ECS with AWS Fargate. The app sits behind an Application Load Balancer (ALB), runs in private subnets across two Availability Zones, and scales automatically on CPU and memory.

This repository contains the infrastructure only. You supply the container image.

![Sample app served through the load balancer](images/nodejsapp.png)

## Architecture

![Architecture diagram](docs/ecs-fargate-nodejs-app.drawio)

### What gets created

| Area | Resources |
| --- | --- |
| Network | VPC, two public and two private subnets, internet gateway, one shared NAT gateway |
| Load balancing | Internet-facing ALB, HTTP listener on port 80, IP target group with a health check on `/` |
| Compute | ECS cluster with Container Insights, Fargate task definition, ECS service |
| Scaling | Target tracking policies for average CPU (70%) and memory (80%) |
| Security | Security groups for the ALB and tasks, a task execution role, and a task role with no permissions attached |
| Logging | CloudWatch log group `/ecs/<project_name>` with 7-day retention |

The VPC, ECS cluster and ECS service use the community [terraform-aws-modules](https://registry.terraform.io/namespaces/terraform-aws-modules).

## Prerequisites

- **Terraform 1.10 or later.** The S3 backend uses `use_lockfile`, which older versions do not support.
- **AWS credentials** that can manage VPC, ECS, load balancing, IAM, CloudWatch and Auto Scaling resources, and can read and write the state bucket.
- **An S3 bucket** for Terraform state.
- **A container image** in a registry the tasks can pull from. The image must:
  - be built for `linux/amd64`
  - listen on the port set by `app_port` (8080 by default), which is also passed in as `PORT`
  - return HTTP 200 on `/`, or the ALB health check fails and ECS keeps replacing the tasks
- **AWS CLI** (optional), for the operations commands below.

## Deploy

> [!IMPORTANT]
> This creates billable resources. The NAT gateway, ALB and Fargate tasks incur charges for as long as they run, even with no traffic. See [Clean up](#clean-up) when you are done.

1. **Set the state backend.** In [infrastructure/providers.tf](infrastructure/providers.tf), change `bucket` to your own bucket, and `key` and `region` if needed. Backend blocks cannot use variables, so edit the values directly.

2. **Create your variables file.**

   ```bash
   cd infrastructure
   cp terraform.tfvars.example terraform.tfvars
   ```

   Set `ecr_repository_url` to your full image URI, including the tag. For example:

   ```hcl
   ecr_repository_url = "<account-id>.dkr.ecr.<region>.amazonaws.com/<repository>:<tag>"
   ```

   `terraform.tfvars` is ignored by Git.

3. **Deploy.**

   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

4. **Open the app.** Tasks can take a few minutes to become healthy after the apply finishes.

   ```bash
   terraform output -raw application_url
   ```

## Configuration

Defaults come from [infrastructure/variables.tf](infrastructure/variables.tf). Values in `terraform.tfvars` override them.

| Variable | Description | Default |
| --- | --- | --- |
| `aws_region` | AWS region | `us-east-1` |
| `project_name` | Prefix for resource names | `CT-ECS` (`nodejs-app` in the example file) |
| `common_tags` | Tags applied to resources | `Environment`, `Project`, `ManagedBy` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `availability_zones` | Availability Zones; must belong to `aws_region` | `us-east-1a`, `us-east-1b` |
| `public_subnets` | Public subnet CIDR blocks | `10.0.101.0/24`, `10.0.102.0/24` |
| `private_subnets` | Private subnet CIDR blocks | `10.0.1.0/24`, `10.0.2.0/24` |
| `ecr_repository_url` | Full image URI, including the tag | Set this to your own image |
| `app_port` | Port the container listens on | `8080` |
| `task_cpu` | Task CPU units (1024 = 1 vCPU) | `256` |
| `task_memory` | Task memory in MB | `512` |
| `log_retention_days` | CloudWatch log retention | `7` |
| `min_capacity` | Minimum number of tasks | `1` |
| `max_capacity` | Maximum number of tasks | `10` |
| `cpu_target_value` | Target average CPU, in percent | `70` |
| `memory_target_value` | Target average memory, in percent | `80` |
| `scale_in_cooldown` | Seconds to wait between scale-in actions | `300` |
| `scale_out_cooldown` | Seconds to wait between scale-out actions | `300` |

Fargate accepts only [certain CPU and memory combinations](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-cpu-memory-error.html).

### Outputs

| Output | Description |
| --- | --- |
| `application_url` | URL of the app |
| `load_balancer_dns_name`, `load_balancer_zone_id` | ALB details, for example for a Route 53 alias record |
| `ecs_cluster_name`, `ecs_cluster_id`, `ecs_cluster_arn` | ECS cluster identifiers |
| `ecs_service_name` | ECS service name |
| `ecs_task_definition_arn` | Current task definition revision |
| `vpc_id`, `vpc_cidr_block`, `public_subnets`, `private_subnets` | Network details |

## Operations

Run these from `infrastructure/`. Add `--region <region>` to the AWS CLI commands if your default region differs from `aws_region`.

**Release a new image.** Change the tag in `ecr_repository_url` and run `terraform apply`. If you reuse a tag such as `latest`, Terraform sees no change, so start the deployment yourself:

```bash
aws ecs update-service \
  --cluster "$(terraform output -raw ecs_cluster_name)" \
  --service "$(terraform output -raw ecs_service_name)" \
  --force-new-deployment
```

**Follow the container logs.** Replace `nodejs-app` with your `project_name`:

```bash
aws logs tail /ecs/nodejs-app --follow
```

**Change the number of tasks.** Adjust `min_capacity` and `max_capacity`. Auto scaling controls the running count, and Terraform ignores changes to it.

### Example: scaled out to 10 tasks

These screenshots are from a deployment with `project_name` set to `CT-ECS`.

![ECS service with 10 of 10 tasks running](images/service_update.png)

![Target group with 10 healthy targets across two Availability Zones](images/alb-target-group.png)

### Troubleshooting

| Symptom | Check |
| --- | --- |
| ALB returns 503 | No task is registered yet. Look at the service's **Events** tab in the ECS console. |
| Tasks start, then stop repeatedly | The app must return 200 on `/` and listen on `app_port`. Check the container logs. |
| `CannotPullContainerError` | Check the image URI and tag. An image in another AWS account also needs a repository policy that allows the pull. |
| `exec format error` in the logs | The image was built for ARM. Rebuild it with `docker build --platform linux/amd64`. |

## Before using this in production

The defaults suit development. Known gaps:

- **No HTTPS.** The ALB security group allows port 443, but only an HTTP listener exists. Add an ACM certificate and an HTTPS listener.
- **Single NAT gateway.** If its Availability Zone fails, tasks in both zones lose outbound access. Set `single_nat_gateway = false` in `main.tf` for one per subnet.
- **One task by default.** Set `min_capacity` to at least 2 to run in both Availability Zones.
- **No ALB deletion protection.** `enable_deletion_protection` is `false`.
- **Fargate Spot is not used.** The cluster defines a Spot strategy, but the service uses the `FARGATE` launch type, which bypasses it. Set `capacity_provider_strategy` on the service to use Spot.

## Clean up

```bash
cd infrastructure
terraform destroy
```

This does not delete the S3 state bucket or your container images.

## Project structure

```text
.
├── docs/                         # Architecture diagram (draw.io)
├── images/                       # README screenshots
├── infrastructure/
│   ├── main.tf                   # VPC and ECS cluster
│   ├── ecs-service.tf            # Task definition, service and auto scaling
│   ├── load-balancer.tf          # ALB, target group and listener
│   ├── iam.tf                    # IAM roles and log group
│   ├── providers.tf              # Provider and state backend
│   ├── variables.tf              # Input variables
│   ├── outputs.tf                # Outputs
│   └── terraform.tfvars.example  # Sample variable values
├── LICENSE
└── README.md
```

## License

Released under the [MIT License](LICENSE).
