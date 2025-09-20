# Text-To-Speech Project on AWS

A Text-to-Speech (TTS) application built with AWS services, deployed via Terraform (Infrastructure as Code). This repo includes frontend, Lambda functions, and Terraform code for provisioning the necessary AWS infrastructure.


# Table of Contents
1. Features
2. Architecture
3. Prerequisites
4. Setup & Deployment
5. Folder Structure
6. Usage
7. Cleaning Up
8. Contributing

# Features
Convert text input to speech using AWS TTS services
Serverless architecture (AWS Lambda)
Automate infrastructure setup using Terraform
Simple frontend to send text and receive audio output

# Architecture
## Frontend
A web UI to input text and trigger speech synthesis.
## Lambda Function
Backend logic to receive text, call AWS Text-to-Speech service (e.g. Amazon Polly or similar), and return audio.
## Terraform (IaC)
All infrastructure components (Lambda, IAM roles/policies, API Gateway or other endpoint, storage if used) are defined as code for reproducible deployments.
## Deployment Script
A shell script (deploy.sh) to facilitate provisioning and deploying the components.

# Prerequisites
## Before you begin, make sure you have:
An AWS account with appropriate permissions (for IAM, Lambda, TTS/Polly, API Gateway, etc.)
AWS CLI installed & configured (aws configure)
Terraform installed (version ≥ X.Y.Z, adjust to what’s used)
Node.js (if frontend uses JS) or other frontend runtime dependencies
A shell environment for running scripts

# Setup & Deployment
## Here’s how to get the project running.
1. Clone repository
git clone https://github.com/Steph-MK/Text-To-Speech-Project-AWS.git
cd Text-To-Speech-Project-AWS
2. Configure AWS credentials (if not already)
aws configure
3. Terraform init & apply
cd terraform
terraform init
terraform apply
4. Deploy frontend & backend
Depending on how deploy.sh is set up:
sh deploy.sh
5. Open the frontend in browser
Use the deployed URL (API Gateway endpoint / fronted host)

# Folder Structure
## Here’s a high-level view of the directory layout:
/
├── frontend/
│   └── src/
│       └── lambda/   # Lambda-compatible code used in backend
│       └── (other frontend files: HTML, JS, CSS, etc.)
├── terraform/
│   └── (Terraform configuration files: main.tf, variables.tf, outputs.tf, etc.)
├── deploy.sh
├── .gitignore
├── .gitattributes

frontend/ — Contains the UI, static assets, and possibly local Lambdas or wrappers.
terraform/ — All infrastructure definitions.
deploy.sh — Script to orchestrate build & deployment steps.

# Usage
## Once deployed:
Navigate to the frontend URL in your browser.
Enter some text to convert to speech.
Submit and wait for the audio output (you may receive a link or direct playback).

If you want to test locally or modify behaviour:
Modify frontend code in frontend/src/...
Modify Lambda logic in the lambda folder
Update Terraform to adjust resources (permissions, memory, API settings, etc.)

# Cleaning Up
To avoid incurring AWS costs, you should destroy the infrastructure when not in use:
cd terraform
terraform destroy
Also remove any deployed frontend hosting if it’s separate (S3, CloudFront, etc.) if applicable.

# Contributing
Contributions are welcome! If you’d like to:
Fix bugs
Improve documentation
Add new features (e.g., support more languages, voices)
Please fork the repo, make your changes, and submit a pull request.


# Authors / Acknowledgements
Steph-MK – original author/maintainer
