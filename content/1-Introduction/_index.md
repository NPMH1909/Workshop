---
title : "Introduction"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 1. </b> "
---

This document provides step-by-step guidance to deploy the **FoodApp – Online Food Ordering Web App** on AWS Cloud using a **Highly Available** and **Auto Scaling** architecture. The goal is to build a system that:

- **Can automatically scale** when traffic increases  
- **Is always available (high availability)** with minimal downtime  
- **Monitors and logs real-time access**  
- **Optimizes cost** by using pay-as-you-go services  

#### Deployment Objectives
- Frontend served from Amazon S3 and CloudFront for performance optimization  
- Node.js backend deployed on EC2 with Auto Scaling Group for elasticity  
- Data stored in Amazon DocumentDB (MongoDB compatible)  
- Image files stored in Amazon S3  
- Order confirmations and OTPs sent via Amazon SES  
- Monitor **frontend access logs** using CloudFront Real-time Logging with **Kinesis Data Stream**

#### Overall Architecture Includes:
- **Frontend**: S3 Static Website Hosting + CloudFront CDN  
- **Backend (Node.js)**: EC2 + PM2, auto-scaled via Auto Scaling Group  
- **Database**: Amazon DocumentDB  
- **Image Storage**: Amazon S3  
- **Email Service**: Amazon SES  
- **Log & Monitoring**:  
  + **CloudFront Real-time Logging**  
  + **Kinesis Data Stream**  
  + **CloudWatch (for backend)**

#### AWS Services Used
- **Networking**:  
  + Amazon VPC, Subnet, Route Table  
  + Internet Gateway, NAT Gateway  
  + Security Groups

- **Compute**:  
  + Amazon EC2, Launch Template  
  + Auto Scaling Group

- **Storage & CDN**:  
  + Amazon S3  
  + Amazon CloudFront

- **Database**:  
  + Amazon DocumentDB (MongoDB compatible)

- **Messaging & Logging**:  
  + Amazon SES  
  + Amazon Kinesis Data Stream  
  + CloudFront Real-time Logging  
  + CloudWatch Logs

- **IAM & Security**:  
  + IAM Role, IAM Policies  
  + Security Groups

#### Sample Source Code

You can refer to the following sample repositories:

- **Backend (Node.js)**: [OrderingFood_Server](https://github.com/NPMH1909/OrderingFood_Server)  
- **Frontend (ReactJS)**: [OrderingFood-Client](https://github.com/NPMH1909/OrderingFood-Client)

{{% notice tip %}}
This guide is structured into **practical deployment steps**, from infrastructure setup, VPC creation, to application deployment, real-time log configuration, and system optimization.
{{% /notice %}}
