---
title : "Deploy Amazon DocumentDB"
date :  "`r Sys.Date()`" 
weight : 5
chapter : false
pre : " <b> 5. </b> "
---

**Amazon DocumentDB** is a NoSQL database service compatible with MongoDB, designed to run on AWS with high scalability, high availability, and simplified management. In the FoodApp system, DocumentDB serves as the **primary data store**, responsible for storing:

- User information  
- Dishes and orders  
- Reviews, feedback, notifications, and more  

Using DocumentDB allows the backend to work easily with **document-based (JSON)** data, which is ideal for applications with flexible schemas and rapid development cycles.

In this chapter, we will deploy DocumentDB with the following steps:

- Create a **Subnet Group** to specify where the cluster will be deployed (within **Private Subnets**)  
- Create the **DocumentDB Cluster** and associate it with the appropriate **VPC**, **Security Group**, **Subnet Group**, and the **EC2 backend**

The cluster will be deployed within a **private network zone**, and only the EC2 backend (via Security Group access) will be allowed to connect to it. This ensures full **data security and network isolation**.

1. [Create Subnet Group](5.1-subnetgroup/)
2. [Create DocumentDB Cluster](5.2-documentdb/)
