---
title : "Create Route Tables"
date :  "`r Sys.Date()`" 
weight : 3 
chapter : false
pre : " <b> 2.3. </b> "
---

Route Tables determine how network traffic is directed within the VPC. Each subnet must be associated with a Route Table to know where to send traffic.

In the FoodApp architecture, we need to create two types of route tables:

- **Public Subnet Route Table:** allows public subnets to access the Internet directly via an Internet Gateway.  
- **Private Subnet Route Table:** allows private subnets to send requests to the Internet via a NAT Gateway while maintaining security.

This section will guide you through creating and configuring both route tables, and associating them with the appropriate subnets.

#### Public Subnet Route Table

1. Create a route table  
- In the **Route tables** tab on the left menu  
- Click **Create route table**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image00.png)

2. Configure the route table  

- Name: `rtb-public-foodapp`  
- VPC: **vpc-foodapp**  
- Click **Create route table**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image01.png)

3. Add route  
- Go to the **Routes** tab and click **Edit routes**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image02.png)

- Click **Add route**  
- Destination: **0.0.0.0/0**  
- Target: **Internet Gateway – igw-foodapp**  
- Click **Save changes**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image03.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image04.png)

4. Associate with Subnet  
- Go to **Subnet associations** tab  
- Click **Edit subnet associations**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image05.png)

- Select:  
  + **subnet-public-1**  
  + **subnet-public-2**  
- Click **Save associations**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image06.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image07.png)


#### Private Subnet Route Table

1. Create a route table  
- Go to the **Route tables** tab in the left menu  
- Click **Create route table**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image08.png)

2. Configure the route table  
- Name: `rtb-private-foodapp`  
- VPC: **vpc-foodapp**  
- Click **Create route table**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image09.png)

3. Add route  
- Go to the **Routes** tab  
- Click **Edit routes**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image10.png)

- Click **Add route**  
- Destination: **0.0.0.0/0**  
- Target: **NAT Gateway – natgw-foodapp**  
- Click **Save changes**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image11.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image12.png)

4. Associate with Subnet  
- Go to **Subnet associations** tab  
- Click **Edit subnet associations**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image13.png)

- Select:  
  + **subnet-private-1**  
  + **subnet-private-2**  
- Click **Save associations**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image14.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image15.png)

{{% notice note %}}
Separating subnets into public and private improves scalability and enhances security, especially when implementing auto scaling or multi-tier architectures.
{{% /notice %}}
