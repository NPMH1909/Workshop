---
title : "Deploying Backend"
date :  "`r Sys.Date()`" 
weight : 6
chapter : false
pre : " <b> 6. </b> "
---

This chapter guides you through deploying the **FoodApp backend** on Amazon EC2 following a **High Availability** architecture. The backend will be deployed step-by-step to ensure:

- Automatic scaling when traffic increases (Auto Scaling)  
- High availability through Load Balancer and Health Checks  
- Monitoring and recovery capability in case of failure  

The steps in this chapter include:

- Installing the backend with PM2  
- **Creating Target Group & Application Load Balancer (ALB)** for distributing requests  
- **Creating AMI & Launch Template** to easily spin up new backend EC2 instances  
- **Creating an Auto Scaling Group (ASG)** to maintain appropriate number of backend instances  

After completing this chapter, you will have a Node.js backend system on AWS that is scalable and highly resilient.

 1. [Configure connection with AWS Services](6.1-ConnectService/)
 2. [Set up PM2](6.2-ConfigurePM2/)
 3. [Create Target Group](6.3-TargetGroup/)
 4. [Create Application Load Balancer](6.4-ALB/)
 5. [Create AMI](6.5-CreateAMI/)
 6. [Create Launch Template](6.6-launchtemplate/)
 7. [Create Auto Scaling Group](6.7-autoscalinggroup/)
