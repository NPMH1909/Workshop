---
title : "Create Internet Gateway, Elastic IP, NAT Gateway"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2.2. </b> "
---

To ensure network connectivity for resources within the VPC, we need to configure core components such as the Internet Gateway and NAT Gateway.

- **Internet Gateway (IGW)** allows resources in **Public Subnets** (like ALB or public EC2) to access the Internet and receive inbound connections.
- **NAT Gateway**, combined with an **Elastic IP**, allows resources in **Private Subnets** (like backend EC2 or DocumentDB) to **send outbound requests to the Internet** (e.g., install packages, update systems) **while remaining private** (no inbound access from the Internet).

{{% notice tip %}}
EC2 instances in **Private Subnets** **cannot connect to the Internet** without a NAT Gateway. This is essential for installing packages, downloading updates, etc.
{{% /notice %}}

---

#### Create Internet Gateway

1. Go to the **Internet gateways** tab
- Click **Create Internet Gateway**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image00.png)

2. Configure Internet Gateway  
- Name tag: `igw-foodapp`
- Click **Create internet gateway**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image01.png)

3. Attach the IGW to the VPC
- Select **igw-foodapp**
- Click **Actions** → **Attach to VPC**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image02.png)

- Available VPCs: Select **vpc-foodapp**
- Click **Attach internet gateway**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image03.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image04.png)

{{% notice info %}}
An IGW only works when it is attached to a specific VPC. Each IGW can be attached to only one VPC at a time.
{{% /notice %}}


#### Create Allocate Elastic IP (EIP)

1. Go to the **Elastic IPs** tab
- Click **Allocate Elastic IP address**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image05.png)

2. Configure the Elastic IP
- Network border group: **ap-southeast-1**
- Add Tag:
  + Key: `Name`
  + Value: `eip-nat-gateway`
- Click **Allocate**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image06.png)

3. Verify the result
- The system will show a success message

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image07.png)

{{% notice note %}}
An Elastic IP is a static IPv4 address provided by AWS, commonly used for NAT Gateway or EC2. Tagging helps in better resource management.
{{% /notice %}}


#### Create NAT Gateway

1. Go to the **NAT gateways** tab in the left menu
- Click **Create NAT gateway**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image08.png)

2. Configure NAT Gateway
- Name: `natgw-foodapp`
- Subnet: **subnet-public-1**
- Elastic IP allocation ID: **eip-nat-gateway**
- Click **Create NAT gateway**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image09.png)

3. Verify the result
- The system will show a success message

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image10.png)

{{% notice warning %}}
NAT Gateways **must be created in a Public Subnet**. If you select a Private Subnet, it will not work.
{{% /notice %}}
