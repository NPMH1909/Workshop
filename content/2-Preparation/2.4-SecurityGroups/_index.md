---
title : "Create Security Groups"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 2.4. </b> "
---

Security Groups (SGs) are virtual firewalls operating at the instance level in Amazon VPC, used to control inbound and outbound traffic for resources such as ALB, EC2, and DocumentDB. Proper configuration of SGs is crucial to ensure **security**, **connectivity**, and **separation of responsibilities** between components.

In the FoodApp system, we will create 3 Security Groups:

- **SG-ALB:** Allows HTTP/HTTPS access from the Internet to the Application Load Balancer.  
- **SG-EC2:** Allows ALB to send requests to the EC2 backend on port 5000.  
- **SG-DOCDB:** Allows the EC2 backend to access DocumentDB (port 27017).  

Correct SG configuration ensures that only **authorized components** can communicate with each other, while blocking unwanted external access.

#### Create Security Group for ALB

1. Initialize Security Group  
- Go to the **Security Groups** tab  
- Click **Create security group**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image00.png)

2. Configure Security Group  

- Security group name: `SG-ALB`  
- Description: `ALB security group`  
- VPC: **vpc-foodapp**  
- Inbound rules:  
  + Click **Add rule**  
  + Type: **HTTP (port 80)**  
    Source: **Anywhere**  
  + Type: **HTTPS (port 443)**  
    Source: **Anywhere**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image01.png)

3. Complete security group creation  
- Click **Create security group**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image02.png)

4. Verify result  
- The system displays a success message  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image03.png)


#### Create Security Group for EC2

1. Initialize Security Group  
- Go to the **Security Groups** tab  
- Click **Create security group**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image04.png)

2. Configure Security Group  

- Security group name: `SG-EC2`  
- Description: `EC2 security group`  
- VPC: **vpc-foodapp**  
- Inbound rules:  
  + Click **Add rule**  
  + Type: **Custom TCP**  
    Port: `5000`  
    Source: **Custom – SG-ALB**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image05.png)

{{% notice warning %}}
Only allow ALB to access the backend via SG, **do not open port 5000 from the Internet** to avoid exposing the direct endpoint.
{{% /notice %}}

3. Complete security group creation  
- Click **Create security group**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image06.png)

4. Verify result  
- The system displays a success message  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image07.png)


#### Create Security Group for DocumentDB

1. Initialize Security Group  
- Go to the **Security Groups** tab  
- Click **Create security group**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image08.png)

2. Configure Security Group  
- Security group name: `SG-DOCDB`  
- Description: `DOCDB security group`  
- VPC: **vpc-foodapp**  
- Inbound rules:  
  + Click **Add rule**  
  + Type: **Custom TCP**  
    Port: `27017`  
    Source: **Custom – SG-EC2**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image09.png)

{{% notice note %}}
Only the EC2 backend should access DocumentDB. Ensure the database is **in the private subnet** and protected from external attacks.
{{% /notice %}}

3. Complete security group creation  
- Click **Create security group**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image10.png)

4. Verify result  
- The system displays a success message  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image11.png)

List of successfully created Security Groups:

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image12.png)
