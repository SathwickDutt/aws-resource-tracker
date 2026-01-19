# AWS Resource Listing Script

## Overview
This Bash script automates the process of listing AWS resources from an AWS account using AWS CLI.  
It helps DevOps engineers quickly identify and audit resources across different AWS services and regions.

---

## Features
- Lists AWS resources using a single command
- Supports multiple AWS services
- Validates AWS CLI installation
- Verifies AWS CLI configuration
- Accepts region and service as arguments
- Lightweight and easy to use

---

## Supported AWS Services
- EC2
- RDS
- S3
- CloudFront
- VPC
- IAM
- Route53
- CloudWatch
- CloudFormation
- Lambda
- SNS
- SQS
- DynamoDB
- EBS

---

## Prerequisites
- Linux / macOS
- AWS CLI installed
- AWS CLI configured using:

aws configure

- Valid IAM permissions (ReadOnlyAccess recommended)

---

## Usage

Syntax:
./aws_resource_list.sh <aws_region> <aws_service>

Example:
./aws_resource_list.sh us-east-1 ec2

---

## Example Commands
./aws_resource_list.sh ap-south-1 s3
./aws_resource_list.sh us-east-1 lambda
./aws_resource_list.sh eu-west-1 rds
./aws_resource_list.sh ap-south-1 dynamodb

---

## Error Handling
The script checks for:
- AWS CLI installation
- AWS CLI configuration
- Correct number of arguments
- Valid AWS service name

---

## Script Details
Author: Sathwick Dutt K  
Version: v0.0.2  
Language: Bash  
Tool: AWS CLI  

---

## IAM Permissions
Required permissions include:
- ec2:Describe*
- s3:ListBucket
- rds:Describe*
- lambda:ListFunctions
- cloudwatch:DescribeAlarms

Using AWS managed policy:
ReadOnlyAccess

---

## Notes
- Service name is case-insensitive
- Region must be valid
- Output is returned in JSON format

---
