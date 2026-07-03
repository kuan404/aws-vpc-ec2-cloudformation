# AWS Infrastructure Automation with AWS CloudFormation

## Overview
This project provisions a foundational AWS network and compute environment entirely through AWS CloudFormation, written in YAML. It began as part of the AWS re/Start Program's Lab Challenge and was extended as hands-on practice in Infrastructure as Code (IaC) — automating resource provisioning rather than configuring everything manually through the AWS Management Console.

## Architecture
The template provisions the following resources:

* **Amazon VPC** — an isolated virtual network for all resources
* **Internet Gateway** — attached to the VPC to enable internet connectivity for the network
* **Security Group** — configured to allow inbound SSH (port 22) access
* **Private Subnet** — a subnet within the VPC with no direct route to the internet
* **Amazon EC2 Instance (t3.micro)** — deployed inside the private subnet, using the latest Amazon Linux 2 AMI resolved dynamically via an SSM public parameter

```
Internet
   |
   v
Internet Gateway  (attached to VPC only — no route into the private subnet)
   |
   v
+-----------------------------------------------------+
| VPC — 10.0.0.0/20                                   |
|                                                     |
|  +------------------------------------------------+ |
|  | Private Subnet — 10.0.0.0/28                   | |
|  | (no route to Internet Gateway)                 | |
|  |                                                | |
|  |  +------------------+     +-----------------+  | |
|  |  |  EC2 Instance    | <-- | Security Group  |  | |
|  |  |  (t3.micro)      |     | Allow SSH 22    |  | |
|  |  +------------------+     +-----------------+  | |
|  |                                                | |
|  +------------------------------------------------+ |
+-----------------------------------------------------+
```

## Notes
* The EC2 instance is deployed in a private subnet by design. It is **not** intended to be accessed directly via SSH or RDP for this project — the private subnet has no route to the Internet Gateway, so the instance has no direct internet exposure or path to the internet.
* The security group allows SSH from `0.0.0.0/0`. This is intentional for lab/demo scope and easy validation, but in a production setting it should be scoped to a specific CIDR range, or replaced entirely with **AWS Systems Manager Session Manager** to avoid an open inbound port.
* All resources are created and destroyed as a single CloudFormation stack, ensuring consistent, repeatable deployments with no manual console steps.

## Tech Stack
`AWS CloudFormation` `YAML` `Amazon VPC` `Amazon EC2`

## Skills Demonstrated
* CloudFormation authoring — parameters, resources, outputs, and intrinsic functions (`!Ref`, `!GetAtt`, `!Select`, `!GetAZs`)
* Dynamic AMI resolution via `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>`, avoiding hardcoded, stale AMI IDs
* Network segmentation — isolating compute resources in a private subnet
* Security group scoping with explicit, auditable ingress rules
* Template validation using `cfn-lint`

## Prerequisites
Before deploying this template, make sure you have:

* A code editor (e.g., VS Code) with a YAML/CloudFormation linter installed (`cfn-lint` recommended)
* An AWS account with sufficient IAM permissions to create VPCs, EC2 instances, and related networking resources — check with your administrator if unsure
* AWS CLI installed and configured, if deploying via CLI

## Deployment Instructions
There are two ways to deploy this template: through the AWS Management Console or the AWS CLI.

### Option 1: AWS Management Console
1. Log into the AWS Management Console, search for **CloudFormation**, and open it.
2. Under **Prerequisite – Prepare template**, select **Choose an existing template**.
3. Under **Specify template**, select **Upload a template file**, then choose `template.yaml`.
4. Name the stack (e.g., `vpc-ec2-stack`) and click **Next**.
5. Proceed through the configuration options and click **Submit**.
6. Wait for the stack status to show `CREATE_COMPLETE`.

### Option 2: AWS CLI
```bash
aws cloudformation create-stack \
  --stack-name vpc-ec2-stack \
  --template-body file://template.yaml \
  --capabilities CAPABILITY_IAM
```

Check deployment status:
```bash
aws cloudformation describe-stacks --stack-name vpc-ec2-stack
```

To tear down the stack:
```bash
aws cloudformation delete-stack --stack-name vpc-ec2-stack
```

## Next Steps
- [ ] Add a NAT Gateway + public subnet to give the private instance outbound internet access without exposing it directly
- [ ] Replace open SSH access with SSM Session Manager
- [ ] Parameterize the allowed SSH CIDR instead of hardcoding `0.0.0.0/0`
- [ ] Add a second Availability Zone for high availability
- [ ] Convert to nested stacks as the template grows in complexity

## Author
Eddie Kuan | [LinkedIn](https://www.linkedin.com/in/eddiekuan/)
