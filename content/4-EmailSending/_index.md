---
title : "Configure Email Sending with Amazon SES"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 4. </b> "
---

Amazon SES (Simple Email Service) is a flexible, secure, and scalable email sending service widely used in modern web systems. In the FoodApp project, Amazon SES will be used to send important emails such as:

- Order confirmation
- E-invoices
- OTP codes and system notifications

Before the application can send emails, we need to **verify the sender email address** in SES to ensure safety and credibility. This section will guide you through creating an email identity, verifying it, and preparing to integrate SES into the backend.

#### Set Up Amazon SES Identity

1. Create an Identity
- Go to the **Amazon SES** service in the AWS Console
- In the **Identities** tab, click **Create Identity**

![image.png](/foodapp-high-availability/images/4-EmailSending/image00.png)

2. Configure Identity
- Identity type: **Email address**
- Enter your email address
- Click **Create identity**

![image.png](/foodapp-high-availability/images/4-EmailSending/image01.png)
![image.png](/foodapp-high-availability/images/4-EmailSending/image02.png)

3. **Verify the Email Address**
- Check your inbox and click the verification link sent by AWS

![image.png](/foodapp-high-availability/images/4-EmailSending/image03.png)

- Once verified successfully, the **Identity status** will change to **Verified**

![image.png](/foodapp-high-availability/images/4-EmailSending/image04.png)

{{% notice warning %}}
Initially, SES operates in **Sandbox Mode**, which means you can only send emails to verified addresses. To send emails to real customers, you must submit a **request to move to Production mode**.
{{% /notice %}}
