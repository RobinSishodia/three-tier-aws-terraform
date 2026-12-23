# Three-Tier Web Application Infrastructure on AWS (Terraform)

A highly available three-tier architecture on AWS, built entirely with Terraform:
an Application Load Balancer, an Auto Scaling group of private web servers, and a
private Multi-AZ-capable MySQL database on RDS.

## Architecture

```mermaid
flowchart TB
    U[Users] --> ALB[Application Load Balancer<br/>public subnets, 2 AZs]
    subgraph VPC[VPC 10.0.0.0/16]
      ALB --> ASG[Auto Scaling Group - EC2 web servers<br/>private app subnets, 2 AZs]
      ASG --> RDS[(RDS MySQL<br/>private data subnets)]
      NAT[NAT Gateway] -.outbound only.- ASG
    end
    IGW[Internet Gateway] --- ALB
    CT[CloudTrail] --> S3[(S3 audit bucket)]
    CW[CloudWatch Alarms] --> SNS[SNS email alerts]
```

| Tier | Subnets | Resources |
|---|---|---|
| Public | 10.0.1.0/24, 10.0.2.0/24 | ALB, NAT Gateway |
| App (private) | 10.0.11.0/24, 10.0.12.0/24 | EC2 Auto Scaling group |
| Data (private) | 10.0.21.0/24, 10.0.22.0/24 | RDS MySQL 8.0 |

## Key features
- **High availability:** every tier spans two Availability Zones (ap-south-1a/1b)
- **Network isolation:** web servers have no public IPs; the data tier has no internet route at all
- **Least-privilege security groups:** Internet -> ALB (80) -> App (80, from ALB only) -> DB (3306, from App only)
- **Auto scaling:** target-tracking policy keeps average CPU near 50% (2-4 instances)
- **Secrets:** RDS master password is generated and stored in AWS Secrets Manager (never in code or Git)
- **Keyless access:** Session Manager via IAM role instead of SSH keys; IMDSv2 enforced
- **Observability and audit:** CloudWatch alarms (unhealthy targets, high CPU) with SNS email alerts; CloudTrail logs to S3
- **Encrypted storage** for RDS

## Project structure
| File | Purpose |
|---|---|
| `providers.tf`, `variables.tf`, `outputs.tf` | Provider, inputs, outputs |
| `vpc.tf`, `network.tf` | VPC, subnets, IGW, NAT, route tables |
| `security_groups.tf` | ALB, app and database security groups |
| `alb.tf`, `compute.tf` | Load balancer, launch template, Auto Scaling group |
| `database.tf` | RDS subnet group and MySQL instance |
| `iam.tf`, `monitoring.tf`, `audit.tf` | IAM role, alarms and scaling, CloudTrail |

## Deploy
```bash
export AWS_REGION=ap-south-1
cat > terraform.tfvars <<'VARS'
alert_email = "you@example.com"
db_multi_az = false   # set true for production
VARS
terraform init
terraform plan
terraform apply
terraform output alb_dns_name   # open http://<value>
```

## Design decisions and trade-offs
- **Single NAT Gateway** to reduce cost; production should use one per AZ to avoid a cross-AZ single point of failure.
- **HTTP only** in this demo; production would add ACM certificate + HTTPS listener and redirect 80 -> 443.
- **Learning settings** on RDS (`skip_final_snapshot`, no deletion protection) so the stack can be destroyed cleanly; production would enable both.
- **Remote state** (S3 + DynamoDB locking) is a natural next step; state is currently local and git-ignored.

## Cleanup
```bash
terraform destroy
```
Resources that bill while running: NAT Gateway, ALB, EC2 instances, RDS.

## Author
Robin Sishodia - [LinkedIn](https://www.linkedin.com/in/robinsishodia) | [GitHub](https://github.com/RobinSishodia)
