---
title : "Store Images with Amazon S3"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 3. </b> "
---

In the FoodApp system, users can upload images of dishes, invoices, or avatars. To store and manage these image files in a durable and accessible way for the frontend, we use **Amazon S3**.

Amazon S3 (Simple Storage Service) is a highly durable, low-cost object storage service that integrates easily with web applications. In this section, we will create a bucket named `orderingfood-images` to:

- Store images uploaded from the frontend/backend
- Allow public access to images via URL (since the frontend needs to display them)
- Configure appropriate access permissions using a **Bucket Policy**

This bucket will be used by the backend to **upload images via SDK**, and the frontend will **load images using their URLs**.

#### Create an S3 Bucket

1. **Initialize the bucket**
- Go to **Amazon S3**, click **Create bucket**  

![image.png](/foodapp-high-availability/images/3-ImageStorage/image00.png)

- Bucket type: **General purpose**
- Bucket name: **orderingfood-images**

![image.png](/foodapp-high-availability/images/3-ImageStorage/image01.png)

2. **Configure Public Access**
- Uncheck **Block all public access**
- Check **I acknowledge that the current settings might result...**

![image.png](/foodapp-high-availability/images/3-ImageStorage/image02.png)

3. **Create the bucket**
- Click **Create bucket**

![image.png](/foodapp-high-availability/images/3-ImageStorage/image03.png)

4. **Set the Bucket Policy**
- Go to the **Permissions** tab, under Bucket Policy, click **Edit**
- Paste the following JSON and click **Save changes**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForObjects",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::orderingfood-/foodapp-high-availability/images/*"
    }
  ]
}
```

![image.png](/foodapp-high-availability/images/3-ImageStorage/image04.png)
![image.png](/foodapp-high-availability/images/3-ImageStorage/image05.png)

{{% notice warning %}}
Granting public read access is necessary for the frontend to display images, but you should only apply this policy to buckets containing static, non-sensitive content.
{{% /notice %}}