# Highly Available Web Application on AWS with Terraform

This project provisions a small web application environment using Terraform:

- A VPC with public subnets in available Availability Zones
- An Internet Gateway and public route table
- An internet-facing Application Load Balancer
- An EC2 Auto Scaling Group registered with an ALB target group
- Security groups that allow instance HTTP traffic only from the ALB
- An Ubuntu AMI selected dynamically from Canonical's published images

## Architecture and scope

The ALB is public. The EC2 instances are placed in public subnets in this learning/demo design so that the bootstrap script can install Apache without a NAT gateway. Their security group does not allow direct inbound internet traffic; HTTP is accepted only from the ALB security group. SSH ingress has been removed.

This is **not a production-ready architecture**. For production, place application instances in private subnets, provide controlled egress (for example, NAT or appropriate VPC endpoints), use HTTPS with an ACM certificate and domain, review WAF and access logging, and add operational monitoring, patching, backup, and deployment controls.

## Prerequisites

- Terraform 1.10 or later
- AWS CLI configured with credentials for the target account
- AWS permissions to create VPC, EC2, Auto Scaling, and ELB resources
- An S3 bucket created for remote Terraform state

## Configure remote state

The S3 backend is deliberately not tied to a personal bucket name.

1. Create a dedicated S3 bucket in the intended region.
2. Enable bucket versioning and block all public access.
3. Copy `backend.hcl.example` to `backend.hcl`.
4. Replace the bucket placeholder in `backend.hcl`.
5. Initialize Terraform:

```bash
cp backend.hcl.example backend.hcl
# Edit backend.hcl and set your bucket name.
terraform init -backend-config=backend.hcl
```

The backend uses S3 native state locking (`use_lockfile`), supported by Terraform 1.10+. Keep `backend.hcl` private; it is git-ignored.

For a local-only experiment, you can initialize without a remote backend:

```bash
terraform init -backend=false
```

## Review and deploy

Review the plan before applying. These commands can create billable AWS resources.

```bash
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

The default region is `eu-west-3`. Override variables in a `terraform.tfvars` file or on the command line. For example:

```bash
terraform plan -var="instance_type=t3.small"
```

## Outputs

After applying, Terraform prints the ALB DNS name and URL.

## Cleanup

When you are finished, review the target workspace and destroy only the resources belonging to this project:

```bash
terraform destroy
```

The S3 state bucket is managed separately and is not deleted by this configuration.

## CI

GitHub Actions runs Terraform formatting and validation on pull requests and pushes to `main`. It does not authenticate to AWS and does not run `terraform apply` or `terraform destroy`. Infrastructure changes must be reviewed and applied deliberately by an operator.

## Cost and security notes

- ALB, EC2, EBS, public IPv4, and data transfer may incur charges.
- The listener currently serves HTTP only. Add an HTTPS listener and ACM certificate before exposing real user traffic.
- The instances have public IPs for this simplified bootstrap design, but inbound web traffic is restricted to the ALB security group and SSH is not exposed.
- Use private subnets and controlled egress for a production design.
- Do not commit AWS credentials, Terraform state, local backend configuration, or private key material.
