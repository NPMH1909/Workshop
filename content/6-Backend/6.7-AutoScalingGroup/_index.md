---
title : "Create Auto Scaling Group"
date :  "`r Sys.Date()`" 
weight : 7
chapter : false
pre : " <b> 6.7. </b> "
---

Auto Scaling Group (ASG) is the component that enables the backend system to **automatically scale based on demand** and **self-heal in case of failures**. When combined with Launch Template and Application Load Balancer (ALB), ASG ensures that the system always maintains a sufficient number of active backend EC2 instances, ready to handle incoming traffic.

In the FoodApp system, the Auto Scaling Group helps:

- Automatically create new EC2 instances from Launch Template `lt-backend-foodapp` when needed  
- Place EC2s into two Private Subnets to improve availability (multi-AZ)  
- Automatically register EC2s to the ALB Target Group `tg-backend`  
- Continuously monitor instance health via ALB Health Check  

This is the final step in building a **Highly Available Web Application** architecture, ensuring the backend is scalable, fault-tolerant, and operates 24/7.

#### Create Auto Scaling Groups

1. Initialize Auto Scaling Group  
- Go to the AWS **EC2 Console**  
- Select the **Auto Scaling groups** tab  
- Click **Create Auto Scaling group**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image00.png)

2. Basic configuration  

- Name: `asg-backend-foodapp`  
- Launch template: **lt-backend-foodapp**  
- Select the latest version  
- Click **Next**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image01.png)  

3. Network configuration  

- VPC: **vpc-foodapp**  
- Availability zones & subnets:
   - **subnet-private-1**  
   - **subnet-private-2**  
- Click **Next**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image02.png)

4. Attach Load Balancer  
- Load balancing: **Attach to an existing load balancer**  
- Existing target group: **tg-backend**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image03.png)

- Enable: **Turn on Elastic Load Balancing health checks**  
- Click **Skip to review**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image04.png)

5. Create Auto Scaling Group  
- Click **Create Auto Scaling group**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image05.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image06.png)

6. Verify the result  
- Go to the **Instances** tab, you’ll see a new EC2 instance automatically launched by the Auto Scaling Group (ASG) using the Launch Template.

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image07.png)

- Navigate to **Target Group**, select the **Targets** tab to check the Health Check status. Ensure that the instance shows as healthy to confirm the backend is functioning properly.

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image08.png)

{{% notice note %}}
It may take 1–2 minutes for the instance state to change from `initial` to `healthy`. Please be patient.
{{% /notice %}}
