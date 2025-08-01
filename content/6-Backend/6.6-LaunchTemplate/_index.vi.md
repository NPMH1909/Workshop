---
title : "Tạo Launch Template"
date :  "`r Sys.Date()`" 
weight : 6
chapter : false
pre : " <b> 6.6. </b> "
---
Launch Template là mẫu cấu hình EC2 giúp tự động khởi tạo các instance theo định dạng chuẩn. Đây là bước cần thiết trước khi triển khai **Auto Scaling Group**, vì ASG sẽ sử dụng template này để tạo ra các backend EC2 mới một cách tự động khi cần mở rộng hoặc thay thế.

Trong hệ thống FoodApp, Launch Template sẽ sử dụng:

- AMI `ami-backend-foodapp` đã tạo trước đó
- Security Group `SG-EC2`
- IAM Role `EC2-Backend-FoodApp-Role`
- Tập lệnh `User data` để tự động khởi động backend bằng PM2 mỗi khi instance mới được tạo

Phần này sẽ giúp đảm bảo mọi instance backend được tạo ra đều có cùng cấu hình, sẵn sàng chạy ứng dụng ngay lập tức khi được ALB phân phối lưu lượng

#### Create Launch Templates

1. Khởi tạo Launch tepmlate

- Truy cập EC2, sau đó chọn mục "Launch Templates" từ menu bên trái.  
- Nhấn **Create launch template**

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image00.png)

2. Nhập tên và chọn AMI
- Đặt tên template: `lt-backend-foodapp`.  
- Trong phần "Application and OS Images"
- Chọn tab **My AMIs** 
- Chọn AMI: `ami-backend-foodapp` đã tạo trước đó.

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image01.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image02.png)

3. Cấu hình loại máy chủ (Instance type)
- Trong mục "Instance type", chọn `t2.micro`. 

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image02-2.png)


4. Thiết lập SSH key và bảo mật
- Chọn SSH Key Pair:  `orderingfoodkey`.  
- Ở mục "Firewall (security groups)", chọn `SG-EC2`.  

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image03.png)

5. Gán IAM Role
- Trong phần "Advanced details", gán IAM Role `EC2-Backend-FoodApp-Role` cho instance.  

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image04.png)

6. Cấu hình User Data khởi tạo lại backend
- Trong phần "User data", thêm đoạn script khởi động tự động server Node.js bằng PM2.  
- Script có tác dụng tự động chạy server ngay khi EC2 được khởi động thông qua Auto Scaling.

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

7. Tạo template hoàn tất
- Kiểm tra lại toàn bộ cấu hình bên phải mục "Summary".
- Nhấn Create launch template.

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image06.png)

8. Kiểm tra kết quả

![image.png](/foodapp-high-availability/images/6-Backend/6.6-LaunchTemplate/image07.png)
