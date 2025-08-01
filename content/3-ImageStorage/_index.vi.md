---
title : "Lưu trữ hình ảnh với S3"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 3. </b> "
---
Trong hệ thống FoodApp, người dùng có thể tải lên hình ảnh món ăn, hóa đơn hoặc avatar. Để lưu trữ và quản lý các tệp hình ảnh này một cách bền vững và có thể truy cập từ frontend, chúng ta sử dụng dịch vụ **Amazon S3**.

Amazon S3 (Simple Storage Service) là dịch vụ lưu trữ đối tượng (object storage) với độ bền cao, chi phí thấp, và dễ tích hợp với các ứng dụng web. Trong phần này, chúng ta sẽ tạo một bucket tên `orderingfood-images` để:

- Lưu trữ các hình ảnh được tải lên từ frontend/backend
- Cho phép public truy cập ảnh qua URL (vì frontend cần hiển thị)
- Cấu hình chính sách quyền truy cập (Bucket Policy) cho phù hợp

Bucket này sẽ được backend sử dụng để **upload ảnh qua SDK**, và frontend sẽ **load ảnh bằng URL**.

#### Tạo S3 bucket

1. **Khởi tạo bucket**
- Truy cập **Amazon S3**, nhấn **Create bucket**  

![image.png](/foodapp-high-availability/images/3-ImageStorage/image00.png)

- Chọn Bucket type: **General purpose**
- Đặt tên bucket: **orderingfood-images**

![image.png](/foodapp-high-availability/images/3-ImageStorage/image01.png)

2. **Cấu hình quyền truy cập công khai**
- Bỏ chọn **Block all public access**
- Chọn **I knowledge that the current settings might result...**

![image.png](/foodapp-high-availability/images/3-ImageStorage/image02.png)

3. **Tạo bucket**
- Nhấn **Create bucket**

![image.png](/foodapp-high-availability/images/3-ImageStorage/image03.png)

4. **Thiết lập Bucket Policy**
- Chọn tab **Permissions**, mục Bucket policy chọn **Edit**
- Dán đoạn cấu hình JSON sau và nhấn **Save changes**:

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
Việc cho phép public đọc ảnh là cần thiết với ứng dụng frontend, nhưng bạn nên chỉ áp dụng chính sách này với các bucket chứa ảnh tĩnh, không dùng cho tài liệu nhạy cảm.
{{% /notice %}}
