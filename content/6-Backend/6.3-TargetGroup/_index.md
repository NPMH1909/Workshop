---
title : "Create Target Group"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 6.3. </b> "
---

A Target Group is a collection of backend instances (e.g., EC2 instances) that the Load Balancer will forward requests to. This is a critical intermediary step that allows the Load Balancer to know where to route the incoming traffic.

In the FoodApp system, we use the Target Group to:

- Link the Application Load Balancer (ALB) with the backend EC2 instances  
- Configure the communication port (5000) for the Node.js backend  
- Set up a **Health Check** so that ALB can automatically verify backend health and only route traffic to **healthy** instances  

Properly configuring the Target Group ensures a stable system, automatically removes non-responsive instances, and lays the foundation for implementing an **Auto Scaling Group** in the next step.

---

#### Create Target Group

1. Initialize Target Group  
- Open the **EC2** service in the AWS Console  
- Select the **Target Groups** section  
- Click **Create target group**  

![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image00.png)


2. Configure Target Group type  
- Target type: select **Instances**  
- Name: `tg-backend`  
- Protocol: `HTTP`, Port: `5000`  
- VPC: select `vpc-foodapp`  

![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image01.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image02.png)


3. Configure Health Check  
- Protocol: `HTTP`  
- Path: `/menu/getall`  
- Port: `traffic port`  
- Success code: `200-299`  
- Click **Next** to continue  

![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image03.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image04.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image05.png)


4. Complete Target Group creation  
- In the **Register targets** step, select the backend EC2 instance to add  
- Click **Include as pending below** to add it  
- Click **Create target group** to finish  

![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image06.png)


5. Verify result  
- Go back to the **Target Groups** tab, select `tg-backend`  
- In the **Targets** tab, the instance will initially show as **Unused**

![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image07.png)

{{% notice info %}}
The Target Group will only begin performing Health Checks after it is attached to a Load Balancer Listener. The **Healthy** status will appear **after** the ALB successfully sends a request to the `/menu/getall` path and receives an HTTP response code in the `200-299` range.
{{% /notice %}}
