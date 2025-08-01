---
title : "Tạo Security Groups"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 2.4. </b> "
---
Security Group (SG) là tường lửa ảo hoạt động ở cấp độ instance trong Amazon VPC, giúp kiểm soát lưu lượng vào và ra cho các tài nguyên như ALB, EC2, DocumentDB. Việc cấu hình chính xác SG là rất quan trọng để đảm bảo **bảo mật**, **tính kết nối** và **phân tách trách nhiệm** giữa các thành phần.

Trong hệ thống FoodApp, ta sẽ tạo 3 Security Group:

- **SG-ALB:** Cho phép truy cập HTTP/HTTPS từ Internet đến Application Load Balancer.
- **SG-EC2:** Cho phép ALB gửi request đến EC2 backend qua cổng 5000.
- **SG-DOCDB:** Cho phép EC2 backend truy cập DocumentDB (port 27017).

Cấu hình SG đúng cách sẽ đảm bảo chỉ có các thành phần **được phép** mới có thể giao tiếp với nhau, đồng thời ngăn chặn các truy cập không mong muốn từ bên ngoài.

#### Tạo Security Group cho ALB

1. Khởi tạo Security Group
- Chọn tab **Security Groups**
- Nhấn **Create security group**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image00.png)

2. Cấu hình Security Group

- Security group name: `SG-ALB`  
- Description: `ALB security group`  
- VPC: **vpc-foodapp**  
- Inbound rules:
  + Nhấn **Add rule**
  + Type: **HTTP (port 80)**  
    Source: **Anywhere**  
  + Type: **HTTPS (port 443)**  
    Source: **Anywhere**  

 ![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image01.png)

3. Hoàn tất tạo security group
- Nhấn **Create security group**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image02.png)

4. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image03.png)


#### Tạo Security Group cho EC2

1. Khởi tạo Security Group
- Chọn tab **Security Groups** 
- Nhấn **Create security group**   

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image04.png)

2. Cấu hình Security Group

- Security group name: `SG-EC2`  
- Description: `EC2 security group`  
- VPC: **vpc-foodapp**  
- Inbound rules:
  + Nhấn **Add rule**
  + type: **Custom TCP**  
    port: `5000`  
    source: **Custom – SG-ALB**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image05.png)

{{% notice warning %}}
Chỉ nên cho phép ALB truy cập vào backend qua SG, **không mở cổng 5000 từ Internet**, tránh lộ endpoint trực tiếp.
{{% /notice %}}

3. Hoàn tất tạo security group
- Nhấn **Create security group**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image06.png)

4. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image07.png)


#### Tạo Security Group cho DocumentDB

1. Khởi tạo Security Group
- Chọn tab **Security Groups**
- Nhấn **Create security group**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image08.png)

2. Cấu hình Security Group
- Security group name: `SG-DOCDB`
- Description: `DOCDB security group`  
- VPC: **vpc-foodapp**  

- Inbound rules:
  + Nhấn **Add rule**
  + Type: **Custom TCP**  
    Port: `27017`  
    Source: **Custom – SG-EC2**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image09.png)

{{% notice note %}}
Chỉ có EC2 backend mới được truy cập DocumentDB, đảm bảo database **nằm trong private subnet** và không bị tấn công từ ngoài.
{{% /notice %}}

3. Hoàn tất tạo security group
- Nhấn **Create security group**

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image10.png)
4. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image11.png)

Danh sách các Security Groups đã tạo thành công
  
![image.png](/foodapp-high-availability/images/2-Preparation/2.4-SecurityGroups/image12.png)
