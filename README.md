# NextWork AWS Cloud Practitioner Roadmap

Hands-on labs from my journey through the [AWS Cloud Practitioner Roadmap](https://nextwork.ai/explore/roadmaps/aws-cloud-practitioner-roadmap) on NextWork.

## About this repo
This is my personal practice space for building my cloud skills. I completed all 24 labs of the roadmap, in 5 parts: AWS setup, networks, databases, security and a three-tier web app. For each lab, I record the steps I took, with screenshots, in simple and professional English.

## Roadmap
**Progress: 24 of 24 published**

| Part | Topic | Published |
|---|---|---|
| 1 | [Get Started with AWS](#part-1-get-started-with-aws) | 3 of 3 |
| 2 | [AWS Networks](#part-2-aws-networks) | 9 of 9 |
| 3 | [AWS Databases](#part-3-aws-databases) | 4 of 4 |
| 4 | [AWS Security](#part-4-aws-security) | 4 of 4 |
| 5 | [AWS Three-Tier Web App](#part-5-aws-three-tier-web-app) | 4 of 4 |

## Part 1: Get Started with AWS

| # | Lab | What you'll do | Time |
|---|---|---|---|
| 1 | [Set Up an AWS Account](labs/part-1-get-started-with-aws/01-set-up-an-aws-account/set-up-an-aws-account.pdf) | Create and verify an account, set up billing, and turn on Free Tier alerts | 10 minutes |
| 2 | [Host a Website on Amazon S3](labs/part-1-get-started-with-aws/02-host-a-website-on-amazon-s3/host-a-website-on-amazon-s3.pdf) | Create a bucket, upload a site, turn on static hosting, fix a 403 error and add a bucket policy | 30 minutes |
| 3 | [Cloud Security with AWS IAM](labs/part-1-get-started-with-aws/03-cloud-security-with-aws-iam/cloud-security-with-aws-iam.pdf) | Control access to EC2 instances using tags, IAM policies, user groups and the Policy Simulator | 30 minutes |

## Part 2: AWS Networks

| # | Lab | What you'll do | Time |
|---|---|---|---|
| 1 | [Build a Virtual Private Cloud](labs/part-2-aws-networks/01-build-a-virtual-private-cloud/build-a-virtual-private-cloud.pdf) | Create a VPC, a subnet and an internet gateway, then try the AWS CLI in CloudShell | 1 hour |
| 2 | [VPC Traffic Flow and Security](labs/part-2-aws-networks/02-vpc-traffic-flow-and-security/vpc-traffic-flow-and-security.pdf) | Set up a route table, security group and network ACL, then track your resources with EC2 Global View | 1 hour |
| 3 | [Creating a Private Subnet](labs/part-2-aws-networks/03-creating-a-private-subnet/creating-a-private-subnet.pdf) | Create a private subnet with its own route table and network ACL | 30 minutes |
| 4 | [Launching VPC Resources](labs/part-2-aws-networks/04-launching-vpc-resources/launching-vpc-resources.pdf) | Launch public and private EC2 instances, then set up a VPC quickly using the VPC resource map | 1 hour |
| 5 | [Testing VPC Connectivity](labs/part-2-aws-networks/05-testing-vpc-connectivity/testing-vpc-connectivity.pdf) | Connect to your servers, fix blocked traffic, and test connectivity with ping and curl | 1 hour |
| 6 | [VPC Peering](labs/part-2-aws-networks/06-vpc-peering/vpc-peering.pdf) | Connect two VPCs with a peering connection, update route tables, and test it with ping | 1 hour |
| 7 | [VPC Monitoring with Flow Logs](labs/part-2-aws-networks/07-vpc-monitoring-with-flow-logs/vpc-monitoring-with-flow-logs.pdf) | Record network traffic with VPC Flow Logs and analyze it with CloudWatch Logs Insights | 1 hour |
| 8 | [Access S3 from a VPC](labs/part-2-aws-networks/08-access-s3-from-a-vpc/access-s3-from-a-vpc.pdf) | Use the AWS CLI on an EC2 instance to list and upload files in an S3 bucket | 30 minutes |
| 9 | [VPC Endpoints](labs/part-2-aws-networks/09-vpc-endpoints/vpc-endpoints.pdf) | Connect your VPC to S3 privately with a gateway endpoint, then control access with bucket and endpoint policies | 1 hour |

## Part 3: AWS Databases

| # | Lab | What you'll do | Time |
|---|---|---|---|
| 1 | [Aurora Database with EC2](labs/part-3-aws-databases/01-aurora-database-with-ec2/aurora-database-with-ec2.pdf) | Create an Aurora MySQL database and connect it to an EC2 web server instance | 1 hour |
| 2 | [Connect a Web App with Aurora](labs/part-3-aws-databases/02-connect-a-web-app-with-aurora/connect-a-web-app-with-aurora.pdf) | Build a PHP web app on EC2 and connect it to your Aurora MySQL database | 1 hour |
| 3 | [Load Data into DynamoDB](labs/part-3-aws-databases/03-load-data-into-dynamodb/load-data-into-dynamodb.pdf) | Create DynamoDB tables with the CLI and load sample data into them | 1 hour |
| 4 | [Query Data with DynamoDB](labs/part-3-aws-databases/04-query-data-with-dynamodb/query-data-with-dynamodb.pdf) | Query DynamoDB tables in the console and the CLI, and run a transaction across two tables | 1 hour |

## Part 4: AWS Security

| # | Lab | What you'll do | Time |
|---|---|---|---|
| 1 | [Encrypt Data with AWS KMS](labs/part-4-aws-security/01-encrypt-data-with-aws-kms/encrypt-data-with-aws-kms.pdf) | Encrypt a DynamoDB table with your own KMS key and test who can read the data | 1 hour |
| 2 | [Threat Detection with GuardDuty](labs/part-4-aws-security/02-threat-detection-with-guardduty/threat-detection-with-guardduty.pdf) | Attack a deliberately insecure web app, then detect the attack and a malware test file with GuardDuty | 2 hours |
| 3 | [Secure Secrets with Secrets Manager](labs/part-4-aws-security/03-secure-secrets-with-secrets-manager/secure-secrets-with-secrets-manager.pdf) | Replace hardcoded AWS credentials in a web app with a secret in Secrets Manager | 2 hours |
| 4 | [Build a Security Monitoring System](labs/part-4-aws-security/04-build-a-security-monitoring-system/build-a-security-monitoring-system.pdf) | Get an email alert when a secret is accessed, using CloudTrail, CloudWatch and SNS | 1.5 hours |

## Part 5: AWS Three-Tier Web App

| # | Lab | What you'll do | Time |
|---|---|---|---|
| 1 | [Website Delivery with CloudFront](labs/part-5-aws-three-tier-web-app/01-website-delivery-with-cloudfront/website-delivery-with-cloudfront.pdf) | Serve a website from a private S3 bucket through CloudFront and compare load times | 1 hour |
| 2 | [APIs with Lambda + API Gateway](labs/part-5-aws-three-tier-web-app/02-apis-with-lambda-api-gateway/apis-with-lambda-api-gateway.pdf) | Build a REST API with a Lambda function, deploy it to a stage and document it | 1 hour |
| 3 | [Fetch Data with AWS Lambda](labs/part-5-aws-three-tier-web-app/03-fetch-data-with-aws-lambda/fetch-data-with-aws-lambda.pdf) | Read a DynamoDB item with a Lambda function and limit its permissions with an inline policy | 1 hour |
| 4 | [Build a Three-Tier Web App](labs/part-5-aws-three-tier-web-app/04-build-a-three-tier-web-app/build-a-three-tier-web-app.pdf) | Connect CloudFront, S3, API Gateway, Lambda and DynamoDB into one web app and fix a CORS error | 2 hours |

## How to use these labs
Follow the parts in order. AWS screens and Free Tier rules change over time, so what you see may differ from the screenshots.

## A note on costs
Some AWS services cost money. Check your plan and billing alerts before you start a lab, and delete your resources when you finish.

## Disclaimer
This is a personal learning project. It is not an official NextWork or AWS repository.
