---
title : "Deploying Frontend and Configuring CloudFront Logging"
date :  "`r Sys.Date()`" 
weight : 7
chapter : false
pre : " <b> 7. </b> "
---

After the backend has been fully deployed with auto-scaling and monitoring capabilities, the next step is to deploy the frontend interface so users can interact with the system.

In this chapter, we will perform a complete frontend deployment including:

- Deploying the frontend source code to **Amazon S3** using Static Website Hosting  
- Creating a **CloudFront Distribution** to accelerate and secure access  
- Enabling **CloudFront Logging** to monitor access activity in real-time and periodically  

After completing this chapter, you will have a publicly deployed frontend that is performance-optimized, fully monitored, and seamlessly integrated with the backend system via Load Balancer.

 1. [Deploy frontend to Amazon S3](7.1-s3static/)
 2. [Create CloudFront Distribution](7.2-cloudfront/)
 3. [Enable CloudFront Logging](7.3-log/)
