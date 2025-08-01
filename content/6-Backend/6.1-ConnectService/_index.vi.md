---
title : "Cấu hình kết nối với AWS Services"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 6.1. </b> "
---
Trong bước này, chúng ta sẽ cấu hình kết nối giữa ứng dụng **Node.js** và các dịch vụ AWS bao gồm:

- **Amazon S3**: dùng để lưu trữ hình ảnh
- **Amazon SES**: dùng để gửi email tự động

#### Cấu hình kết nối Node.js với Amazon S3

1. Cài đặt AWS SDK
```bash
npm install aws-sdk
```
2. Cấu hình AWS SDK trong Node.js
   
Tạo một file **s3.config.js** trong thư mục cấu hình của bạn để cài đặt kết nối với S3.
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
3. Tạo middleware để xử lý việc upload hình ảnh lên S3
   
Chúng ta sẽ sử dụng **multer** và **multer-s3** để xử lý việc tải lên hình ảnh lên S3. Bạn sẽ cần cài đặt multer và multer-s3:
```bash
npm install multer multer-s3
```
Tạo một file middleware uploadFiles.js để xử lý việc upload:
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
   next();  // Tiếp tục với các bước tiếp theo
});
};
export default uploadFiles;
```
{{% notice note %}}
  **orderingfood-images** là tên bucket trên S3
{{% /notice %}}

#### Cấu hình kết nối Node.js với Amazon SES
Để sử dụng SES cho việc gửi email, chúng ta cũng sẽ sử dụng AWS SDK for JavaScript.
1. Cài đặt AWS SDK và Nodemailer
```bash
npm install aws-sdk nodemailer
```
2. Cấu hình SES và Nodemailer
   
Tạo một file **mail.config.js** để cấu hình SES và Nodemailer:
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
3. Sử dụng Nodemailer với SES để gửi email
Sử dụng **transporter** từ **Nodemailer** để gửi email thông qua **SES**. Đoạn mã dưới đây là ví dụ về cách gửi email:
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