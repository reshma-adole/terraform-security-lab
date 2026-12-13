
# Secure AWS S3 Bucket using Terraform

## Project Overview
This project demonstrates how to create and secure an AWS S3 bucket using Terraform (Infrastructure as Code).

## Technologies Used
- AWS S3
- Terraform
- AWS CLI
- Visual Studio Code
- HCL

## Security Implementations

1. S3 Block Public Access enabled.
2. Server-side encryption enabled using AES256 (SSE-S3).
3. S3 Bucket Versioning enabled.
4. Infrastructure managed through Terraform.

## AWS Region
ap-south-1 (Mumbai)

## Terraform Commands

Initialize:
terraform init

Format:
terraform fmt

Validate:
terraform validate

Preview:
terraform plan

Deploy:
terraform apply

Cleanup:
terraform destroy

## Security Best Practices
- Avoid hardcoding AWS credentials.
- Never commit Terraform state files.
- Use .gitignore to exclude sensitive files.
- Review Terraform plan before applying changes.

## Author
Reshma Adole
