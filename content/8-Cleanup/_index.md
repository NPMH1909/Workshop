+++
title = "Resource Cleanup"
date = 2021
weight = 8
chapter = false
pre = "<b>8. </b>"
+++

We will go through the following steps to delete all resources created during this hands-on lab.
#### Delete Distribution
1. Select the distribution  
2. Click **Disable**

![image](/foodapp-high-availability/images/8-Cleanup/distribute00.png)

3. Confirm **Disable**

![image](/foodapp-high-availability/images/8-Cleanup/distribute01.png)

4. Click **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/distribute02.png)

5. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/distribute03.png)

#### Delete Data Stream
1. Select the data stream  
2. Click **Actions**  
3. Choose **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/stream00.png)

4. Type `delete`  
5. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/stream01.png)

#### Delete S3 Bucket
1. Select the bucket  
2. Click **Empty**

![image](/foodapp-high-availability/images/8-Cleanup/s300.png)

3. Type `permanently delete`  
4. Confirm **Empty**

![image](/foodapp-high-availability/images/8-Cleanup/s301.png)

5. Click **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/s302.png)

6. Enter the bucket name  
7. Confirm **Delete bucket**

![image](/foodapp-high-availability/images/8-Cleanup/s303.png)

#### Delete Auto Scaling Group
1. Select the Auto Scaling Group  
2. Click **Actions**  
3. Choose **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/asg00.png)

4. Type `delete`  
5. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/asg01.png)

#### Delete Launch Template
1. Select the Launch Template  
2. Click **Actions**  
3. Choose **Delete template**

![image](/foodapp-high-availability/images/8-Cleanup/lt00.png)

4. Type `delete`  
5. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/lt01.png)

#### Delete Amazon Machine Image (AMI)
1. Select the AMI  
2. Click **Actions**  
3. Choose **Deregister AMI**

![image](/foodapp-high-availability/images/8-Cleanup/ami00.png)

4. Confirm **Deregister AMI**

![image](/foodapp-high-availability/images/8-Cleanup/ami01.png)

#### Delete Elastic Load Balancer
1. Select the load balancer  
2. Click **Actions**  
3. Choose **Delete load balancer**

![image](/foodapp-high-availability/images/8-Cleanup/alb00.png)

4. Type `confirm`  
5. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/alb01.png)

#### Delete Target Group
1. Select the target group  
2. Click **Actions**  
3. Choose **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/tg00.png)

4. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/tg01.png)

#### Delete DocumentDB Cluster
1. Select the cluster  
2. Click **Actions**  
3. Choose **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/db00.png)

4. Select **No**  
5. Check **I acknowledge that upon cluster deletion**  
6. Enter `delete entire cluster`  
7. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/db01.png)

#### Delete Subnet Group
1. Select the subnet group  
2. Click **Actions**  
3. Choose **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/subgroup00.png)

4. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/subgroup01.png)

#### Terminate EC2 Instance
1. Select the instance  
2. Click **Instance state**  
3. Choose **Terminate instance**

![image](/foodapp-high-availability/images/8-Cleanup/ec200.png)

4. Confirm **Terminate**

![image](/foodapp-high-availability/images/8-Cleanup/ec201.png)

#### Delete NAT Gateway
1. Select the NAT gateway  
2. Click **Instance state**  
3. Choose **Terminate instance**

![image](/foodapp-high-availability/images/8-Cleanup/ngw00.png)

4. Confirm **Terminate**

![image](/foodapp-high-availability/images/8-Cleanup/ngw01.png)

#### Delete Route Table
1. Select the route table  
2. Click **Actions**  
3. Choose **Edit subnet associations**

![image](/foodapp-high-availability/images/8-Cleanup/rtb00.png)

4. Uncheck all subnets  
5. Click **Save associations**

![image](/foodapp-high-availability/images/8-Cleanup/rtb01.png)

6. Click **Actions**  
7. Choose **Delete route table**

![image](/foodapp-high-availability/images/8-Cleanup/rtb02.png)

8. Enter `delete`  
9. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/rtb03.png)

#### Delete Internet Gateway
1. Select the internet gateway  
2. Click **Actions**  
3. Choose **Detach from VPC**

![image](/foodapp-high-availability/images/8-Cleanup/igw00.png)

4. Confirm **Detach internet gateway**

![image](/foodapp-high-availability/images/8-Cleanup/igw01.png)

5. Click **Actions**  
6. Choose **Delete internet gateway**

![image](/foodapp-high-availability/images/8-Cleanup/igw02.png)

7. Enter `delete`  
8. Confirm **Delete internet gateway**

![image](/foodapp-high-availability/images/8-Cleanup/igw03.png)

#### Release Elastic IP Address
1. Select the Elastic IP  
2. Click **Actions**  
3. Choose **Release Elastic IP addresses**

![image](/foodapp-high-availability/images/8-Cleanup/eip00.png)

4. Confirm **Release**

![image](/foodapp-high-availability/images/8-Cleanup/eip01.png)

#### Delete Subnet
1. Select the subnet  
2. Click **Actions**  
3. Choose **Delete subnet**

![image](/foodapp-high-availability/images/8-Cleanup/subnet00.png)

4. Enter `delete`  
5. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/subnet01.png)

#### Delete VPC
1. Select the VPC  
2. Click **Actions**  
3. Choose **Delete VPC**

![image](/foodapp-high-availability/images/8-Cleanup/vpc00.png)

4. Enter `delete`  
5. Confirm **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/vpc01.png)
