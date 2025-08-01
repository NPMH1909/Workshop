---
title : "Tạo Subnet Group"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---
Trước khi tạo DocumentDB Cluster, chúng ta cần khai báo một **Subnet Group** – đây là tập hợp các subnet trong một VPC mà DocumentDB có thể triển khai các instance.

Việc sử dụng Subnet Group cho phép DocumentDB:

- Tự động phân phối các node vào các **Availability Zone khác nhau** (HA – High Availability)
- **Giới hạn việc triển khai vào các subnet bảo mật** (Private Subnet), ngăn truy cập trực tiếp từ Internet

Trong hệ thống FoodApp, chúng ta sẽ tạo một Subnet Group gồm `subnet-private-1` và `subnet-private-2` để đảm bảo DocumentDB được triển khai trong vùng mạng riêng và an toàn.

#### Tạo Subnet Group

1. Khởi tạo Subnet group
- Truy cập [Amazon DocumentDB](https://console.aws.amazon.com/docdb)
- Chọn tab **Subnet groups**
- Nhấn **Create** 

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.1-SubnetGroup/image00.png)

2. Cấu hình Subnet Group và hoàn tất

- Name:`docdb-subnet-group`
- Description: `DocumentDB subnet group for FoodApp`
- VPC: **vpc-foodapp**  
- Availability zones & subnets:  
   - **subnet-private-1** (AZ: **ap-southeast-1a**)  
   - **subnet-private-2** (AZ: **ap-southeast-1b**)
- Nhấn **Create** để hoàn tất  

{{% notice warning %}}
Phải chọn **ít nhất 2 subnet thuộc 2 AZ khác nhau** để DocumentDB có thể hoạt động trong chế độ High Availability. Nếu chỉ chọn 1 AZ, việc tạo cluster sẽ thất bại.
{{% /notice %}}

![image.png](/foodapp-high-availability/images/5-DocumentDB/5.1-SubnetGroup/image01.png)
![image.png](/foodapp-high-availability/images/5-DocumentDB/5.1-SubnetGroup/image02.png)

{{% notice note %}}
Subnet dùng cho DocumentDB **phải là Private Subnet** và phải có cấu hình Route Table đúng (không có route đi qua Internet Gateway).
{{% /notice %}}