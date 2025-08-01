---
title : "Create VPC and Subnet"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 2.1. </b> "
---

Creating a VPC and Subnets is the foundational step in setting up the network architecture for the FoodApp system. The VPC allows you to isolate and control resources within a private network space, while Subnets enable the separation of infrastructure into Public and Private zones. This ensures security, scalability, and logical organization for components like EC2, ALB, DocumentDB, etc.

In this section, we will create:
- 1 VPC with CIDR block `10.0.0.0/16`
- 2 Public Subnets (for ALB, public EC2)
- 2 Private Subnets (for database and secure backend)
---

#### Create VPC

1. Launch VPC creation
- Open the [**VPC Dashboard**](https://console.aws.amazon.com/vpc/home) on AWS Console.  
- Click **Create VPC**.

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image00.png)

2. Configure the VPC  
- **Resource to create**: Select **VPC only**  
- **Name tag**: Enter `vpc-foodapp`  
- **IPv4 CIDR block**: `10.0.0.0/16`  
- Click **Create VPC** to finish.

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image01.png)

3. Verify the result  
- Once created, a success message for the new VPC will appear.

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image02.png)

#### Create Subnets

1. Launch Subnet creation  
- Open the **VPC Dashboard**, then go to the **Subnets** tab.  
- Click **Create subnet**

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image03.png)

2. Configure Subnet  
- Public Subnet 1  
  - VPC ID: Select **vpc-foodapp**  
  - Subnet name: `subnet-public-1`  
  - Availability Zone: **ap-southeast-1a**  
  - IPv4 subnet CIDR block: `10.0.1.0/24`  
  - Click **Create subnet**

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image04.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image05.png)

3. Verify the result  
- A success message will confirm the creation.

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image06.png)


Repeat the process for the following subnets:

- Public Subnet 2  
  - VPC ID: Select **vpc-foodapp**  
  - Subnet name: `subnet-public-2`  
  - Availability Zone: **ap-southeast-1b**  
  - IPv4 subnet CIDR block: `10.0.2.0/24`

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image07.png)

- Private Subnet 1  
  - VPC ID: Select **vpc-foodapp**  
  - Subnet name: `subnet-private-1`  
  - Availability Zone: **ap-southeast-1a**  
  - IPv4 subnet CIDR block: `10.0.11.0/24`

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image08.png)

- Private Subnet 2  
  - VPC ID: Select **vpc-foodapp**  
  - Subnet name: `subnet-private-2`  
  - Availability Zone: **ap-southeast-1b**  
  - IPv4 subnet CIDR block: `10.0.12.0/24`

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image09.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image10.png)

{{% notice note %}}
Public Subnets are associated with a **Route Table connected to an Internet Gateway**, whereas Private Subnets have **no route to the Internet**, making them ideal for secure backend or database workloads.
{{% /notice %}}
