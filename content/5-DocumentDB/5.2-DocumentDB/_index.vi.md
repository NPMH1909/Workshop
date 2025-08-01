---
title : "Tạo Cluster"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---
Sau khi đã tạo Subnet Group và cấu hình mạng đầy đủ, bước tiếp theo là khởi tạo **DocumentDB Cluster** – đây là nơi lưu trữ toàn bộ dữ liệu chính cho hệ thống FoodApp.

Amazon DocumentDB là dịch vụ cơ sở dữ liệu NoSQL tương thích với MongoDB, được tối ưu cho hiệu năng cao, khả năng mở rộng và độ bền dữ liệu trên nền tảng AWS.

Trong phần này, ta sẽ:

- Tạo một **DocumentDB Cluster** tên `docdb-foodapp` với 1 instance chính và 1 replica để đảm bảo tính sẵn sàng
- Kết nối cluster với **EC2 backend** (đã tạo trước đó)
- Cấu hình Subnet Group, Security Group, và thông tin đăng nhập (username/password)
- Đảm bảo dữ liệu được triển khai trong Private Subnet và chỉ EC2 backend có quyền truy cập

Cluster này sẽ là nơi backend thực hiện các thao tác CRUD liên quan đến người dùng, đơn hàng, món ăn, v.v.

#### Tạo Cluster

1. Khởi tạo Cluster
- Truy cập [Amazon DocumentDB](https://console.aws.amazon.com/docdb)  
- Chọn tab **Clusters**
- Nhấn **Create**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image00.png)

2. Cấu hình Cluster cơ bản

- Cluster type: **Instance-based cluster**  
- Cluster identifier:  `docdb-foodapp`
- Engine version: **5.0.0**  
- Number of regular replica instances: **1**  
- Instance class: **db.t3.medium**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image01.png)

{{% notice info %}}
Cấu hình 1 replica giúp tăng tính sẵn sàng (high availability). Khi node chính lỗi, hệ thống có thể tự động failover sang replica.
{{% /notice %}}

3. Thiết lập kết nối
- Cluster storage configuration: **Amazon DocumentDB Standard**  
- Connectivity: **Connect to an EC2 compute resource**  
- EC2 instance: **ec2-backend-foodapp**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image02.png)

4. Thiết lập xác thực & mạng
- Authentication:
   - username: `Npmh`
   - method: **Self managed**
   - password: ******

- Network settings:
   - VPC: **vpc-foodapp**
   - Subnet group: **docdb-subnet-group**
   - VPC security groups: **SG-DOCDB**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image03.png)

{{% notice note %}}
Chỉ nên để DocumentDB trong **Private Subnet**, tránh truy cập trực tiếp từ Internet để tăng bảo mật.
{{% /notice %}}

5. Tạo Cluster 
- Nhấn **Create cluster**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image04.png)
![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image05.png)

6. Thêm Replica Instance
- Chọn tab **Instances**, nhấn **Add instance**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image06.png)

- Cấu hình
   - Instance identifier: `docdb-foodapp2`
   - Instance class: **db.t3.medium**
   - Nhấn **Create**

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image07.png)
![image.png](/foodapp-high-availability/images/5-DocumentDB/5.2-DocumentDB/image08.png)

