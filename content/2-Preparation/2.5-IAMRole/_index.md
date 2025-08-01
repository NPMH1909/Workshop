---
title : "Create IAM Role EC2"
date :  "`r Sys.Date()`" 
weight : 5 
chapter : false
pre : " <b> 2.5 </b> "
---

IAM Role is a secure and flexible way to grant permissions to AWS services such as EC2 without using Access Key/Secret Key. Assigning an IAM Role to EC2 allows the backend to:

- Access **Amazon DocumentDB** to read/write data  
- Send **logs to CloudWatch**  
- Send **emails via Amazon SES**  
- Communicate with **SSM (AWS Systems Manager)** for easier server management via AWS Console  

In this section, we will:

- Create a **Custom Policy** to allow EC2 to query necessary information from DocumentDB and other services  
- Attach this policy along with other required ones to an **IAM Role for EC2**  
- Use this IAM Role when launching the backend EC2 instance later  

#### Create Policies

1. Create a new policy  
- Go to [**IAM**](https://console.aws.amazon.com/iam/home)  
- Select the **Policies** tab  
- Click **Create policy**

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image00.png)

2. Configure access rights for the policy  
- Go to the **JSON** tab  
- Paste the following configuration:
```json
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "DocumentDBAccess",
                "Effect": "Allow",
                "Action": [
                    "rds:DescribeDBClusters",
                    "rds:DescribeDBInstances",
                    "rds:DescribeDBSubnetGroups",
                    "rds:ListTagsForResource",
                    "cloudwatch:GetMetricData",
                    "cloudwatch:ListMetrics",
                    "cloudwatch:GetMetricStatistics",
                    "logs:DescribeLogStreams",
                    "logs:GetLogEvents",
                    "logs:FilterLogEvents",
                    "ec2:DescribeSecurityGroups",
                    "ec2:DescribeSubnets",
                    "ec2:DescribeVpcs"
                ],
                "Resource": "*"
            }
        ]
    }
```

{{% notice info %}}
Only grant Describe permissions to RDS and EC2. No write access is needed to follow the principle of least privilege.
{{% /notice %}}

- Click **Next**

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image01.png)

3. Name and create the policy  
- Enter name: `CustomDocumentDBAccess`  
- Click **Create policy**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image02.png)

4. Verify result  
- The system will display a success message  

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image03.png)

#### Create Role

1. Initialize IAM Role  
- In the IAM console, go to the **Roles** tab  
- Click **Create role**

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image04.png)

- Select **Trusted entity type**: `AWS service`  
- Select **Use case**: `EC2`  
- Click **Next**

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image05.png)

2. Attach required policies to the role  
- Search and select the following policies:
   - `AmazonSSMManagedInstanceCore`  
   - `CloudWatchAgentServerPolicy`  
   - `AmazonS3FullAccess`  
   - `CustomDocumentDBAccess`  
   - `AmazonSESFullAccess`  

{{% notice warning %}}
If you want to limit permissions for S3 or SES, you can create a custom policy instead of using FullAccess.
{{% /notice %}}

- Click **Next**

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image06.png)

3. Name and create the role  
- Enter role name: `EC2-Backend-FoodApp-Role`  
- Click **Create role**

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image07.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image08.png)

4. Verify result  
- The system will display a success message

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image09.png)

{{% notice note %}}
This IAM Role will be attached to the backend EC2 instance in the next step to ensure secure communication with services like SES, S3, DocumentDB, and CloudWatch.
{{% /notice %}}
