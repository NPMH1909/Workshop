---
title : "Create Cluster"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

After creating the Subnet Group and configuring the networking setup, the next step is to initialize a **DocumentDB Cluster** – this will serve as the main data store for the FoodApp system.

Amazon DocumentDB is a MongoDB-compatible NoSQL database service optimized for high performance, scalability, and durability on AWS.

In this section, we will:

- Create a **DocumentDB Cluster** named `docdb-foodapp` with 1 primary instance and 1 replica to ensure high availability  
- Connect the cluster to the **backend EC2 instance** (created previously)  
- Configure Subnet Group, Security Group, and login credentials (username/password)  
- Ensure data is deployed in Private Subnets and accessible only from the EC2 backend  

This cluster will handle all backend CRUD operations related to users, orders, food items, etc.

#### Create Cluster

1. Initialize the Cluster  
- Go to [Amazon DocumentDB](https://console.aws.amazon.com/docdb)  
- Select the **Clusters** tab  
- Click **Create**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image00.png)

2. Basic Cluster Configuration  

- Cluster type: **Instance-based cluster**  
- Cluster identifier: `docdb-foodapp`  
- Engine version: **5.0.0**  
- Number of regular replica instances: **1**  
- Instance class: **db.t3.medium**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image01.png)

{{% notice info %}}
Adding one replica increases **high availability**. If the primary node fails, the system can automatically fail over to the replica.
{{% /notice %}}

3. Connection Settings  
- Cluster storage configuration: **Amazon DocumentDB Standard**  
- Connectivity: **Connect to an EC2 compute resource**  
- EC2 instance: **ec2-backend-foodapp**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image02.png)

4. Authentication & Networking  
- Authentication:  
   - Username: `Npmh`  
   - Method: **Self managed**  
   - Password: ******  

- Network settings:  
   - VPC: **vpc-foodapp**  
   - Subnet group: **docdb-subnet-group**  
   - VPC security groups: **SG-DOCDB**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image03.png)

{{% notice note %}}
DocumentDB should only be deployed in a **Private Subnet** to avoid direct internet access and enhance security.
{{% /notice %}}

5. Create the Cluster  
- Click **Create cluster**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image04.png)
![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image05.png)

6. Add a Replica Instance  
- Go to the **Instances** tab and click **Add instance**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image06.png)

- Configuration:  
   - Instance identifier: `docdb-foodapp2`  
   - Instance class: **db.t3.medium**  
   - Click **Create**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image07.png)
![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image08.png)
