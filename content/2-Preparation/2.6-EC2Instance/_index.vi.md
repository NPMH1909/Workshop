---
title : "Tạo EC2 instance"
date :  "`r Sys.Date()`" 
weight : 6
chapter : false
pre : " <b> 2.6. </b> "
---
EC2 instance sẽ đóng vai trò là **backend server** cho hệ thống FoodApp, xử lý các request từ frontend, tương tác với DocumentDB, gửi email qua Amazon SES và lưu trữ ảnh lên Amazon S3.

Trong phần này, chúng ta sẽ tạo một EC2 instance có các đặc điểm:

- Sử dụng **Ubuntu 22.04 LTS** để dễ cài đặt môi trường Node.js
- Đặt trong **Private Subnet** để đảm bảo bảo mật (chỉ ALB có thể truy cập)
- Gắn **IAM Role** (`EC2-Backend-FoodApp-Role`) để EC2 có quyền gọi các dịch vụ AWS như SES, S3, DocumentDB
- Gắn **Security Group SG-EC2**, chỉ cho phép ALB gửi request đến cổng 5000

Sau khi tạo, EC2 sẽ được sử dụng để triển khai mã nguồn backend Node.js của FoodApp.

#### Tạo EC2 Instance

1. Khởi tạo EC2 Instance
- Truy cập vào [**EC2 Dashboard**](https://console.aws.amazon.com/ec2/v2/home)
- Chọn tab **Instances**
- Nhấn **Launch instances**

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image00.png)

2. Cấu hình instance

- Name: `ec2-backend-foodapp`
- Application and OS images:  
   - Chọn: **Quick Start**  
   - OS: **Ubuntu**  
   - AMI: **Ubuntu Server 22.04 LTS**

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image01.png)

- Instance type: **t2.micro**  
- Key pair: chọn **orderingfoodkey**

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image02.png)

- Network settings:
   - VPC: chọn **vpc-foodapp**
   - Subnet: **subnet-private-1**
   - Firewall: **Select existing security group**
   - Common security groups: chọn **SG-EC2**

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image03.png)

- Advanced detail:
   - IAM instance profile: chọn **EC2-Backend-FoodApp-Role**
- Nhấn **Launch instance** để hoàn tất

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image04.png)

{{% notice tip %}}
IAM Role sẽ cấp quyền cho EC2 backend có thể **gửi log, truy vấn DocumentDB, gửi email qua SES, tải ảnh lên S3** mà không cần Access Key.
{{% /notice %}}

3. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.6-EC2Instance/image05.png)
