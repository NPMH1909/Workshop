---
title : "Create EC2 instance"
date :  "`r Sys.Date()`" 
weight : 6
chapter : false
pre : " <b> 2.6. </b> "
---

The EC2 instance will serve as the **backend server** for the FoodApp system. It will handle requests from the frontend, interact with DocumentDB, send emails via Amazon SES, and store images in Amazon S3.

In this section, we will create an EC2 instance with the following characteristics:

- Use **Ubuntu 22.04 LTS** for easy Node.js environment setup  
- Place it in a **Private Subnet** to enhance security (only accessible via ALB)  
- Attach **IAM Role** (`EC2-Backend-FoodApp-Role`) to allow EC2 to interact with AWS services like SES, S3, and DocumentDB  
- Attach **Security Group SG-EC2**, which only allows traffic from ALB to port 5000  

After creation, this EC2 instance will be used to deploy the FoodApp Node.js backend source code.

#### Create EC2 Instance

1. Initialize EC2 Instance  
- Go to the [**EC2 Dashboard**](https://console.aws.amazon.com/ec2/v2/home)
- Select the **Instances** tab  
- Click **Launch instances**

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image00.png)

2. Configure the instance  

- Name: `ec2-backend-foodapp`  
- Application and OS images:  
   - Choose: **Quick Start**  
   - OS: **Ubuntu**  
   - AMI: **Ubuntu Server 22.04 LTS**

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image01.png)

- Instance type: **t2.micro**  
- Key pair: select **orderingfoodkey**

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image02.png)

- Network settings:  
   - VPC: select **vpc-foodapp**  
   - Subnet: **subnet-private-1**  
   - Firewall: **Select existing security group**  
   - Common security groups: select **SG-EC2**

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image03.png)

- Advanced details:  
   - IAM instance profile: select **EC2-Backend-FoodApp-Role**  
- Click **Launch instance** to complete

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image04.png)

{{% notice tip %}}
The IAM Role allows the backend EC2 instance to **send logs, query DocumentDB, send emails via SES, and upload images to S3** without using access keys.
{{% /notice %}}

3. Verify result  
- The system will display a success confirmation message

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image05.png)
