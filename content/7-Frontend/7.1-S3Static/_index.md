---
title : "Deploy frontend to Amazon S3"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 7.1. </b> "
---
Amazon S3 allows you to deploy static frontend applications (HTML, CSS, JS) in a simple, fast, and efficient way. In this section, we will:

- Create an S3 bucket to store frontend source code  
- Enable Static Website Hosting  
- Grant public access so users can view the site  
- Access the website via the S3 endpoint

After completing this step, you’ll have a publicly accessible frontend website that can be tested and connected to the backend running on the Load Balancer.

#### Create bucket

1. Update environment variables  
- Update the backend API to use the HTTPS domain: `https://food.npmhfoodapp.online/`

2. Build the frontend using the command
```bash
npm run build
```

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image00.png)

- The `dist` folder will be generated

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image01.png)

3. Create the bucket  
- Go to **S3**  
- Click **Create bucket**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image02.png)

4. Configure the bucket  
- **Bucket type**: Select **General purpose**  
- **Bucket name**: `foodapp-frontend-v1`

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image03.png)

- Uncheck: **Block all public access**  
- Check: **I acknowledge that the current settings might result in this bucket and the objects within becoming public**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image04.png)
- Click **Create bucket**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image05.png)

5. Upload source code to the bucket  
- Select the newly created bucket

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image06.png)
- In the **Objects** tab, click **Upload**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image07.png)
- Select all files from the generated `dist` folder  
- Click **Upload**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image08.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image09.png)

6. Enable Static Website Hosting  
- Inside the bucket, go to the **Properties** tab

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image10.png)  
- In the **Static website hosting** section, click **Edit**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image11.png)  
- Select **Enable**  
- **Index document**: `index.html`  
- **Error document**: `index.html`

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image12.png)
- Click **Save changes**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image13.png)

{{% notice warning %}}
If you do not grant public access as shown above, users will receive an Access Denied error when visiting the site. Make sure **Block all public access** is unchecked and the bucket policy is correctly applied.
{{% /notice %}}

7. Set access permissions  
- Go to the **Permissions** tab  
- Click **Edit**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image14.png)
- Add the following code to the bucket policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
        "Sid": "PublicReadForWebsite",
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::foodapp-frontend-v1/*"
        }
    ]
}
```
- Click **Save changes**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image15.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image16.png)

8. Verify the result  
- Go to the **Properties** tab and copy the **Bucket website endpoint**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image17.png)  
- Visit the DNS endpoint:  
`http://foodapp-frontend-v1.s3-website-ap-southeast-1.amazonaws.com`  
to verify whether the website has been successfully deployed to S3.

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image18.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image19.png)
