---
title : "Create Amazon Machine Image"
date :  "`r Sys.Date()`" 
weight : 5
chapter : false
pre : " <b> 6.5. </b> "
---

After fully installing and configuring the backend on EC2 (including source code, `.env` file, PM2, etc.), the next step is to create a complete backup of the current system in the form of an **Amazon Machine Image (AMI)**.

An **AMI** contains the full operating system, backend application, and current configurations of the EC2 instance. Creating an AMI allows you to:

- Deploy multiple identical backend EC2s in an Auto Scaling Group (ASG)  
- Ensure all backend instances have the same configuration  
- Reduce the time required for manual backend setup during system scaling  

In this section, we will create the AMI `ami-backend-foodapp` from the instance `ec2-backend-foodapp` to prepare for the next steps: creating a Launch Template and Auto Scaling Group.

#### Create AMIs

1. Initialize AMI creation  
- Go to the AWS **EC2 Console**, select the **Instances** tab from the left menu  
- Select the running instance named `ec2-backend-foodapp`  
- Click the **Actions** button, choose **Image and templates**, then select **Create image**

![image.png](/foodapp-high-availability/images/6-Backend/6.5-CreateAMI/image00.png)

2. Enter details and create AMI  
- On the **Create image** screen, set the image name to `ami-backend-foodapp`  
- Click **Create image**

![image.png](/foodapp-high-availability/images/6-Backend/6.5-CreateAMI/image01.png)

3. Check AMI creation progress  
- After creation, the AMI will appear under the **AMIs** tab.  
- Its initial status will be "Pending", and after a few minutes it will change to "Available"

![image.png](/foodapp-high-availability/images/6-Backend/6.5-CreateAMI/image02.png)
