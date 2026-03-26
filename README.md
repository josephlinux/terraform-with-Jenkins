# Terraform Infrastructure - Jenkins Deployment

This Terraform project manages a complete AWS infrastructure for deploying and running a Jenkins server. It includes VPC networking, security groups, an Application Load Balancer (ALB), Route53 DNS setup, and ACM certificate management.

## Architecture Overview

The infrastructure is organized into the following modules:

- **`networking`**: VPC, Public and Private Subnets, Internet Gateway, and Route Tables.
- **`security-groups`**: Security groups for the Jenkins EC2 instance and the Load Balancer.
- **`jenkins`**: EC2 instance deployment with an automated Jenkins installation script.
- **`load-balancer`**: Application Load Balancer with HTTP (80) and HTTPS (443) listeners.
- **`load-balancer-target-group`**: Target group and attachment for the Jenkins instance.
- **`hosted-zone`**: Route53 Alias records for custom domain support.
- **`certificate-manager`**: ACM SSL/TLS certificates with DNS validation.

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) (v1.0.0+)
- [AWS CLI](https://aws.amazon.com/cli/) configured with appropriate permissions.
- An existing S3 bucket for remote state (configured in `remote_backend_s3.tf`).

## Getting Started

1.  **Initialize Terraform**:
    ```bash
    terraform init
    ```

2.  **Configure Variables**:
    Update `terraform.tfvars` with your specific values, including your SSH key paths and domain names.

3.  **Plan the Infrastructure**:
    ```bash
    terraform plan
    ```

4.  **Apply Changes**:
    ```bash
    terraform apply
    ```

## Input Variables

| Name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `vpc_cidr` | CIDR block for the VPC | `string` | - |
| `vpc_name` | Name tag for the VPC | `string` | - |
| `cidr_public_subnet` | List of public subnet CIDRs | `list(string)` | - |
| `cidr_private_subnet` | List of private subnet CIDRs | `list(string)` | - |
| `eu_availability_zone` | List of availability zones | `list(string)` | - |
| `public_key` | SSH Public Key content | `string` | - |
| `ssh_key_path` | Local path to the public SSH key | `string` | `~/.ssh/id_rsa.pub` |
| `ssh_private_key_path` | Local path to the private SSH key | `string` | `~/.ssh/id_rsa` |
| `ec2_ami_id` | AMI ID for the Jenkins instance | `string` | - |

## Outputs

- `dev_proj_1_vpc_id`: The ID of the created VPC.
- `dev_proj_1_public_subnets`: IDs of the public subnets.
- `dev_proj_1_ec2_instance_public_ip`: Public IP of the Jenkins server.
- `ssh_connection_string_for_ec2`: A pre-formatted SSH command to connect to the Jenkins instance.
- `aws_lb_dns_name`: The DNS name of the Application Load Balancer.

## Portability & Security

- **Remote State**: Managed via S3 for collaborative development.
- **Parameterized Keys**: SSH keys are parameterized to avoid hardcoded absolute paths.
- **IMDSv2**: Enforced on the Jenkins EC2 instance for enhanced security.
- **SSL/TLS**: Automated certificate management via ACM.

---
**Maintenance**: This infrastructure is maintained as code for consistency and reproducibility.