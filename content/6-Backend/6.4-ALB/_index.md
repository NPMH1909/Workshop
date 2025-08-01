---
title : "Create Application Load Balancer"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 6.4. </b> "
---

Application Load Balancer (ALB) is responsible for **distributing HTTP/HTTPS traffic** from users to backend EC2 instances, ensuring the system is **stable, scalable**, and **capable of automatically removing unresponsive instances**.

In the FoodApp system, ALB helps:

- Receive requests from the Internet via port 80 (HTTP)  
- Forward requests to EC2 instances in the Target Group `tg-backend`  
- Use Health Checks to route traffic only to "healthy" backends  
- Act as the single access point for users, allowing backend instances to be deployed in private subnets  

This section will guide you through creating an **Application Load Balancer `alb-foodapp`**, associated with VPC `vpc-foodapp`, operating across 2 Public Subnets, using Security Group `SG-ALB`, and linking to the pre-created Target Group.

---

#### Create Certificate

1. Request a certificate  
- Open the AWS Console and search for **Certificate Manager**  
- In the **List certificates** tab, click **Request** to create a new certificate

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image00.png)

2. Enter domain name information  
- In **Fully qualified domain name**, enter:  
   `food.npmhfoodapp.online`  
- Keep the default options:  
   - **Allow export**: select `Disable export`  
   - **Validation method**: `DNS validation – recommended`  
   - **Key algorithm**: `RSA 2048`  
- Click **Request** to proceed

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image01.png)  
![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image02.png)

3. Get DNS validation record  
- The status will be `Pending validation`  
- Copy the following values:  
   - **CNAME name**  
   - **CNAME value**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image03.png)

4. Add DNS record at domain management page (TenTen.vn)  
- Visit: [https://domain.tenten.vn](https://domain.tenten.vn)  
- Add a CNAME record:  
   - **Type**: `CNAME`  
   - **Name**: paste `CNAME name`  
   - **Value**: paste `CNAME value`  
- Click **Save** to complete

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image04.png)

5. Wait for successful validation  
- Return to the ACM interface  
- The status will change from `Pending validation` to **Issued**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image05.png)


#### Create Load Balancer

1. Initialize Load Balancer  
- Go to the **EC2** service  
- In the left menu, select **Load Balancers**  
- Click **Create load balancer**  
- Under Load Balancer type, choose **Application Load Balancer (ALB)** and click **Create**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image06.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image07.png)

2. Basic configuration  
- Name: `alb-foodapp`  
- Scheme: `Internet-facing`  
- IP address type: `IPv4`

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image08.png)

3. Network mapping  
- Select VPC: `vpc-foodapp`  
- Choose 2 public subnets in 2 different Availability Zones:  
   - `subnet-public-1` (10.0.1.0/24)  
   - `subnet-public-2` (10.0.2.0/24)  
- Select Security Group: `SG-ALB` (allow port 443)

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image09.png)

4. Configure HTTPS Listener  
- Protocol: `HTTPS`  
- Port: `443`  
- Default action: forward to Target Group `tg-backend` (port 5000)  
- Choose SSL certificate:  
   - Certificate source: `From ACM`  
   - Certificate: `food.npmhfoodapp.online`  
   - Security policy: `ELBSecurityPolicy-TLS13-1-2-Res-2021-06 (recommended)`

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image10.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image11.png)

5. Review and create Load Balancer  
- Review all configurations on the **Review** page  
- Click **Create load balancer**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image12.png)

6. Record Load Balancer DNS name  
- After creation is successful, record the DNS value, for example:  
   `alb-foodapp-465071925.ap-southeast-1.elb.amazonaws.com`

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image13.png)

7. Update DNS record at TenTen.vn  
- Visit the domain management page: [https://domain.tenten.vn](https://domain.tenten.vn)  
- Add a CNAME record:  
   - **Name**: `food`  
   - **Type**: `CNAME`  
   - **Value**: `alb-foodapp-465071925.ap-southeast-1.elb.amazonaws.com`  
- Click **Save**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image14.png)

{{% notice info %}}
DNS updates may take a few minutes to several hours to propagate globally.
{{% /notice %}}

8. Visit the website using the configured domain:  
- Address: `https://food.npmhfoodapp.online`  
- The browser will connect through ALB using HTTPS and forwa

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image16.png)
