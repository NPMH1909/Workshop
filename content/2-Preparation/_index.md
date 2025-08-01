---
title : "Preparing AWS Infrastructure"
date :  "`r Sys.Date()`" 
weight : 2 
chapter : false
pre : " <b> 2. </b> "
---

Before deploying the backend and frontend components of the FoodApp system, we need to set up a secure and standardized network infrastructure on AWS. This chapter provides step-by-step instructions to configure the essential network components to ensure the system is scalable, secure, and stable.

The components we will configure include:

- **VPC and Subnets:** Create an isolated network environment by splitting Public and Private subnets across Availability Zones (AZs).
- **Internet Gateway and NAT Gateway:** Enable internet access for resources in both Public and Private subnets.
- **Route Tables:** Define routing paths for network traffic to the appropriate gateways.
- **Security Groups:** Configure instance-level firewalls to restrict access to services such as EC2, ALB, DocumentDB, etc.
- **IAM Role:** Grant EC2 permission to access AWS services such as S3, SES, CloudWatch, and DocumentDB.
- **EC2 Instance:** Launch the backend server to handle APIs and communicate with other AWS services.

Once you complete this chapter, you’ll have a foundational network infrastructure ready to support the full system deployment.

 1. [Create VPC and Subnets](2.1-vpcandsubnets/)
 2. [Create Internet Gateway, Elastic IP, NAT Gateway](2.2-gateway/)
 3. [Create Route Tables](2.3-routetables/)
 4. [Create Security Groups](2.4-securitygroups/)
 5. [Create EC2 IAM Role](2.5-iamrole/)
 6. [Launch EC2 Instance](2.6-ec2instance/)
