---
title : "Create Launch Template"
date :  "`r Sys.Date()`" 
weight : 6
chapter : false
pre : " <b> 6.6. </b> "
---

Launch Template is a predefined EC2 configuration template that allows automatic and standardized instance creation. This is a required step before deploying the **Auto Scaling Group**, as ASG uses this template to automatically create new backend EC2 instances when scaling or replacing failed instances.

In the FoodApp system, the Launch Template will include:

- The pre-created AMI `ami-backend-foodapp`  
- Security Group `SG-EC2`  
- IAM Role `EC2-Backend-FoodApp-Role`  
- A `User data` script to automatically start the backend using PM2 whenever a new instance is launched  

This ensures that every backend instance created will have a consistent configuration and will be ready to serve traffic immediately once registered with the ALB.

#### Create Launch Templates

1. Initialize the Launch Template  

- Go to the **EC2** service, then select **Launch Templates** from the left menu.  
- Click **Create launch template**

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image00.png)

2. Enter name and select AMI  
- Template name: `lt-backend-foodapp`  
- Under **Application and OS Images**  
- Select the **My AMIs** tab  
- Choose the AMI: `ami-backend-foodapp` (created earlier)

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image01.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image02.png)

3. Configure instance type  
- In the **Instance type** section, select `t2.micro`

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image02-2.png)

4. Set SSH key and security  
- SSH Key Pair: `orderingfoodkey`  
- Under **Firewall (security groups)**, select `SG-EC2`

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image03.png)

5. Attach IAM Role  
- Under **Advanced details**, assign IAM Role `EC2-Backend-FoodApp-Role` to the instance

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image04.png)

6. Add User Data to automatically start backend  
- In the **User data** section, insert the startup script to automatically launch the Node.js backend using PM2  
- This ensures the backend server runs immediately once the EC2 is launched via Auto Scaling

```bash
#!/bin/bash
cd /home/ssm-user/foodapp-backend
npm install -g pm2
npm install
pm2 start server.js
pm2 save
pm2 startup
```

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image05.png)

7. Finalize template creation  
- Review all settings on the right in the **Summary** section  
- Click **Create launch template**

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image06.png)

8. Verify the result  

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image07.png)
