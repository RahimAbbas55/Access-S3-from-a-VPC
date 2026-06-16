<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Access S3 from a VPC

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-s3)

**Author:** irahimsindhu@gmail.com  
**Email:** irahimsindhu@gmail.com

---

## Access S3 from a VPC

![Image](http://learn.nextwork.org/affectionate_olive_majestic_marjoram/uploads/aws-networks-s3_3e1e79a2)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is a service that allows you to create a private, isolated network within AWS where you can launch and manage resources such as EC2 instances, databases, and applications. It is useful because it gives you control over your network configuration, including IP address ranges, subnets, route tables, and security settings, helping you build secure and scalable cloud environments.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to launch my EC2 instance, create a S3 bucket, connect my EC2 instance with my S3 bucket.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was the simplicity and the proper guidance.

### This project took me...

This project took me 24 minutes to complete.

---

## In the first part of my project...

### Step 1 - Architecture set up

In this step, I will launch a VPC from scratch and an EC2 instance in my VPC.

### Step 2 - Connect to my EC2 instance

In this step, I will connect directly to my EC2 instance.

### Step 3 - Set up access keys

In this step, I will do the following:
- Give your EC2 instance access to your AWS environment.

---

## Architecture set up

I started my project by launching a VPC and an EC2 instance inside my VPC.

I also set up my brand new S3 bucket and uploaded 2 files from my computer to S3

![Image](http://learn.nextwork.org/affectionate_olive_majestic_marjoram/uploads/aws-networks-s3_4334d777)

---

## Running CLI commands

AWS CLI is a command-line tool for managing and interacting with Amazon Web Services (AWS) resources. I have access to AWS CLI because it is installed and configured on my system with valid AWS credentials and permissions, allowing me to execute AWS commands and manage AWS services from the command line.

The first command I ran was. "aws s3 ls" . This command is used to list all the S3 buckets in your AWS environment.

The second command I ran was "aws configure" . This command is used to set up the AWS CLI with the credentials and default settings it needs to access your AWS account.

![Image](http://learn.nextwork.org/affectionate_olive_majestic_marjoram/uploads/aws-networks-s3_e7fa8776)

---

## Access keys

### Credentials

To set up my EC2 instance to interact with my AWS environment, I attached an IAM role to the instance, allowing it to obtain temporary AWS credentials automatically without storing access keys.

Access keys are the credentials for your applications and other servers to log into AWS and talk to your AWS services/resources.

Secret access keys are like a password that pairs with your access keys. Anyone have this secret access keys can gain access to your account.

### Best practice

Although I'm using access keys in this project, a best practice alternative is to use AWS IAM roles, which provide temporary credentials and eliminate the need to store long-term access keys

---

## In the second part of my project...

### Step 4 - Set up an S3 bucket

In this step, I will be launching an S3 bucket.

### Step 5 - Connecting to my S3 bucket

In this step, I will do the following:
- Head back to your EC2 instance.
- Get your EC2 instance to interact with your S3 bucket

---

## Connecting to my S3 bucket

The first command I ran was. "aws s3 ls" . This command is used to list all the S3 buckets in your AWS environment.

When I ran the command aws s3 ls again, the terminal responded with:

2026-06-16 21:22:33 nextwork-vpc-project-rahim
This indicated that my AWS CLI credentials were configured correctly and that my EC2 instance was able to successfully communicate with Amazon S3. The output showed that the S3 bucket nextwork-vpc-project-rahim was accessible from the instance.

![Image](http://learn.nextwork.org/affectionate_olive_majestic_marjoram/uploads/aws-networks-s3_4334d778)

---

## Connecting to my S3 bucket

Another CLI command I ran was "aws s3 ls s3://nextwork-vpc-project-rahim". This command returned the contents of my S3 bucket.

![Image](http://learn.nextwork.org/affectionate_olive_majestic_marjoram/uploads/aws-networks-s3_4334d779)

---

## Uploading objects to S3

To upload a new file to my bucket, I first ran the command sudo touch /tmp/test.txt. This command creates an empty file named test.txt in the /tmp directory. The sudo command runs the operation with elevated privileges, while touch creates the file if it does not already exist. This file can then be uploaded to an S3 bucket using the AWS CLI.

The second command I ran was aws s3 cp /tmp/test.txt s3://nextwork-vpc-project-rahim. This command uploads the file test.txt from the local /tmp directory to the S3 bucket nextwork-vpc-project-rahim. The cp (copy) operation transfers the file from the EC2 instance to Amazon S3, making it available in the bucket.

The third command I ran was "aws s3 ls s3://nextwork-vpc-project-rahim", which validated that the new file I created has been added to my S3 bucket.

![Image](http://learn.nextwork.org/affectionate_olive_majestic_marjoram/uploads/aws-networks-s3_3e1e79a2)

---

---
