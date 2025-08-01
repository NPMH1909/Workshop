---
title : "Create Subnet Group"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

Before creating a DocumentDB Cluster, we need to define a **Subnet Group** – this is a set of subnets within a VPC where DocumentDB instances can be deployed.

Using a Subnet Group allows DocumentDB to:

- Automatically distribute nodes across **different Availability Zones** (HA – High Availability)  
- **Restrict deployments to secure subnets** (Private Subnets), preventing direct access from the Internet  

In the FoodApp system, we will create a Subnet Group consisting of `subnet-private-1` and `subnet-private-2` to ensure that DocumentDB is deployed within a private and secure network zone.

#### Create Subnet Group

1. Initialize Subnet Group  
- Go to [Amazon DocumentDB](https://console.aws.amazon.com/docdb)  
- Select the **Subnet groups** tab  
- Click **Create**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.1-SubnetGroup/image00.png)

2. Configure Subnet Group and finish  

- Name: `docdb-subnet-group`  
- Description: `DocumentDB subnet group for FoodApp`  
- VPC: **vpc-foodapp**  
- Availability zones & subnets:  
   - **subnet-private-1** (AZ: **ap-southeast-1a**)  
   - **subnet-private-2** (AZ: **ap-southeast-1b**)  
- Click **Create** to finish

{{% notice warning %}}
You must select **at least 2 subnets in different Availability Zones** for DocumentDB to support High Availability. If you select only one AZ, cluster creation will fail.
{{% /notice %}}

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.1-SubnetGroup/image01.png)
![image.png](/foodapp-high-availability/images/5-DocumentDB/5.1-SubnetGroup/image02.png)

{{% notice note %}}
Subnets used for DocumentDB **must be Private Subnets** and have a correct Route Table configuration (i.e., no route through an Internet Gateway).
{{% /notice %}}
