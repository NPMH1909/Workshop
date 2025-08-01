---
title : "Triển khai frontend lên Amazon S3"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 7.1. </b> "
---
Amazon S3 cho phép triển khai các ứng dụng frontend tĩnh (HTML, CSS, JS) một cách đơn giản, nhanh chóng và hiệu quả. Trong phần này, ta sẽ:

- Tạo bucket S3 để chứa mã nguồn frontend
- Bật tính năng Static Website Hosting
- Cấp quyền public để người dùng có thể truy cập
- Truy cập website thông qua endpoint S3

Sau bước này, bạn sẽ có một website frontend hoạt động công khai, có thể test và kết nối được với backend đang chạy trên Load Balancer.


#### Create bucket
1. Cập nhật biến môi trường
- Cập nhật API backend thông qua domain HTTPS: `https://food.npmhfoodapp.online/`
2. Build frontend với lệnh
```bash
npm run build
```

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image00.png)

- Thư mục dist sẽ được tạo ra

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image01.png)

3. Khởi tạo bucket
- Truy cập **S3**
- Nhấn **Create bucket**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image02.png)

4. Cấu hình bucket
- **Bucket type**: Chọn **General purpose**  
- **Bucket name**: `foodapp-frontend-v1`

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image03.png)

- Bỏ chọn: **Block all public access**  
- Chọn: **I acknowledge that the current settings might result in this bucket and the objects within becoming public**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image04.png)
- Nhấn **Create bucket**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image05.png)

5. Tải source code lên bucket
- Chọn bucket vừa tạo

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image06.png)
- Tại tab **Objects**, chọn **Upload**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image07.png)
- Chọn tất cả file trong thư mục dist vừa được tạo ra
- Nhấn **Upload**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image08.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image09.png)

6. Bật Static Website Hosting
- Vào bucket, chọn tab **Properties**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image10.png)
- Trong mục **Static website hosting**, chọn **Edit**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image11.png)
- Chọn **Enable**  
- **Index document**: `index.html`  
- **Error document**: `index.html`  

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image12.png)
- Nhấn **Save changes**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image13.png)
{{% notice warning %}}
Nếu không cấp quyền công khai như trên, người dùng sẽ nhận lỗi Access Denied khi truy cập website. Hãy đảm bảo Block all public access đã được bỏ chọn và bucket policy đã được áp dụng chính xác.
{{% /notice %}}

7. Thiết lập quyền truy cập
- Chọn tab **Permissions**
- Nhấn **Edit**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image14.png)
- Thêm đoạn code sau vào policy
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
- Nhấn **Save changes**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image15.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image16.png)

8. Kiểm tra kết quả
- Vào tab **Properties**, sao chép **Bucket website endpoint**

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image17.png)
- Truy cập DNS endpoint:
`http://foodapp-frontend-v1.s3-website-ap-southeast-1.amazonaws.com`
để kiểm tra xem website đã được deploy thành công trên S3 hay chưa.

![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image18.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.1-S3/image19.png)


