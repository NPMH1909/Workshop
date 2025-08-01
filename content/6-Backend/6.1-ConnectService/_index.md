---
title : "Configure connection to AWS Services"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 6.1. </b> "
---

In this step, we will configure the connection between the **Node.js** application and AWS services including:

- **Amazon S3**: used for image storage  
- **Amazon SES**: used to send automated emails  

#### Configure Node.js connection with Amazon S3

1. Install AWS SDK
```bash
npm install aws-sdk
```
2. Configure AWS SDK in Node.js
   
Create a file named **s3.config.js** in your config directory to establish the connection with S3.
```javascript
import AWS from 'aws-sdk';
import dotenv from 'dotenv';
const s3 = new AWS.S3({
accessKeyId: process.env.ACCESSKEYID,
secretAccessKey: process.env.SECRETACCESSKEY,
region: process.env.REGION,
});
export default s3;
```
3. Create middleware to handle image uploads to S3
   
We will use **multer** and **multer-s3** to handle file uploads to **S3**. Install the required packages:
```bash
npm install multer multer-s3
```
Create a middleware file uploadFiles.js to handle uploads:
```javascript
import multer from 'multer';
import multerS3 from 'multer-s3';
import s3 from '../configs/s3.config.js';
const upload = multer({
storage: multerS3({
   s3: s3,
   bucket: 'orderingfood-images',  
   contentType: multerS3.AUTO_CONTENT_TYPE,
   metadata: (req, file, cb) => {
      cb(null, { fieldName: file.fieldname });
   },
   key: (req, file, cb) => {
      const fileName = `${Date.now()}-${file.originalname}`;
      cb(null, fileName);  // Tạo tên file duy nhất
   },
}),
});

const uploadFiles = (req, res, next) => {
upload.single('image')(req, res, (err) => {
   if (err) {
      return res.status(400).json({
      success: false,
      message: 'Lỗi trong quá trình upload hình ảnh.',
      error: err.message,
      });
   }
   next();  
});
};
export default uploadFiles;
```
{{% notice note %}}
  **orderingfood-images** is the name of the S3 bucket.
{{% /notice %}}

#### Configure Node.js connection with Amazon SES
To use SES for sending emails, we will also use the AWS SDK for JavaScript.
1. Install AWS SDK and Nodemailer
```bash
npm install aws-sdk nodemailer
```
2. Configure SES and Nodemailer
   
Create a file **mail.config.js** to set up SES and Nodemailer:
```javascript
import dotenv from 'dotenv';
import AWS from 'aws-sdk';
import nodemailer from 'nodemailer';

dotenv.config();
AWS.config.update({
accessKeyId: process.env.ACCESS_KEY_ID,
secretAccessKey: process.env.SECRET_ACCESS_KEY,
region: process.env.REGION,
});
const ses = new AWS.SES({ apiVersion: '2010-12-01' });

export const transporter = nodemailer.createTransport({
SES: { ses, aws: AWS },
});
export const MAIL_CONFIG = {
FROM_EMAIL: process.env.SES_FROM_EMAIL, 
};
```
3. Send email using Nodemailer and SES

Use the **transporter** from **Nodemailer** to send email via **SES**. The following code demonstrates how to send an email:

```javascript
import { transporter, MAIL_CONFIG } from '../configs/mail.config.js';
const sendMail = async ({ to, subject, html }) => {
const mailData = {
   from: MAIL_CONFIG.FROM_EMAIL,
   to,
   subject,
   html,
};

try {
   const info = await transporter.sendMail(mailData);
   console.log('Email sent:', info.messageId);
   return {
      from: info.envelope.from,
      to: info.envelope.to,
      subject,
      html,
   };
} catch (error) {
   console.error('Error sending email:', error);
   throw error;
}
};
```