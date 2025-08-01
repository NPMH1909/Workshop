---
title : "Create CloudFront Distribution"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 7.2. </b> "
---

Create a CloudFront Distribution to deliver your frontend’s static content quickly and securely via AWS’s global CDN network.

CloudFront helps reduce page load latency, protect your application with HTTPS, and allows seamless integration with S3 for more efficient and flexible frontend deployment.

#### Tạo CloudFront Distribution

1. Initialize CloudFront Distribution  
- Go to the **CloudFront** service  
- Select the **Distributions** tab  
- Click **Create distribution**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image00.png)


2. Configure the distribution  
- **Distribution name**: `orderingfood-static-frontend`  
- Select: **Single website or app**  
- Click **Next**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image01.png)

- **Origin type**: Amazon S3  
- **S3 origin**: `foodapp-frontend-v1.s3.ap-southeast-1.amazonaws.com`  
- Tick **Allow private S3 bucket access to CloudFront - *Recommended***  
- Click **Next**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image02.png)

- Select **Do not enable security protections**  
- Click **Next**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image03.png)

- Review configuration information  
- Click **Create distribution**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image04.png)


3. Set Default root object  
- Go to the **General** tab of the newly created distribution  
- Click **Edit**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image05.png)

- In the **Default root object** field, enter: `index.html`  
- Click **Save changes**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image06.png)


4. Create Origin  
- Go to the **Origins** tab  
- Click **Create origin**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image07.png)

- In **Origin domain**, choose:  
  `foodapp-frontend-v1.s3-website-ap-southeast-1.amazonaws.com`  
- Click **Create origin**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image08.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image09.png)


5. Update Behavior  
- Go to the **Behaviors** tab of the distribution  
- Select the behavior and click **Edit**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image10.png)

- In the **Origin** section, re-select:  
  `foodapp-frontend-v1.s3-website-ap-southeast-1.amazonaws.com`  
- Click **Save changes**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image11.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image12.png)

{{% notice warning %}}
If you don’t select the correct origin in `s3-website` format, your site will return an `AccessDenied` error because S3 by default does not support static website hosting via the API interface.
{{% /notice %}}


6. Verify CloudFront operation  
- Go to the **General** tab of the distribution  
- Copy the **Domain name**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image13.png)

- Open the domain in a browser:  
  `https://d1d8ru89vhbyvx.cloudfront.net/`  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image14.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image15.png)
