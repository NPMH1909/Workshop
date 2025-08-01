---
title : "Tạo Internet Gateway, Elastic IP, NAT Gateway"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2.2. </b> "
---
Để đảm bảo kết nối mạng cho các tài nguyên trong VPC, chúng ta cần thiết lập các thành phần cốt lõi như Internet Gateway và NAT Gateway.

- **Internet Gateway (IGW)** cho phép các tài nguyên trong **Public Subnet** (như ALB hoặc EC2 public) truy cập Internet và nhận kết nối từ bên ngoài.
- **NAT Gateway** kết hợp với **Elastic IP** cho phép các tài nguyên trong **Private Subnet** (như EC2 backend, DocumentDB) **gửi request ra Internet** (như cập nhật hệ thống, cài đặt gói) mà vẫn **giữ được tính riêng tư** (không nhận request từ ngoài).

{{% notice tip %}}
Các EC2 trong **Private Subnet** sẽ **không thể kết nối Internet** nếu không có NAT Gateway. Điều này rất quan trọng để cài đặt thư viện, cập nhật hệ thống, v.v.
{{% /notice %}}

#### Tạo Internet Gateway

1. Khởi tạo Internet gateway
- Chọn tab **Internet gateways**
- Nhấn **Create Internet Gateway**.

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image00.png)

2. Cấu hình Internet gateway

- Name tag: `igw-foodapp`
- Nhấn **Create internet gateway**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image01.png)

3. Gắn internet gateway cho vpc

- Chọn **igw-foodapp**
- Nhấn **Actions**
- Chọn **Attach to VPC**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image02.png)

 - Available VPCs: Chọn **vpc-foodapp**
 - Nhấn **Attach internet gateway**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image03.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image04.png)

{{% notice info %}}
IGW sẽ chỉ hoạt động khi bạn gán nó vào một VPC cụ thể. Một IGW chỉ gắn được cho một VPC tại một thời điểm.
{{% /notice %}}

#### Tạo Elastic IP (EIP)

1. Khởi tạo Elastic IP
- Chọn tab **Elastic IPs**
- Nhấn **Allocate Elastic IP address**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image05.png)

2. Cấu hình Elastic IP address
- Network border group: **ap-southeast-1**
- Thêm tab: 
  + Key: `Name`
  + Value: `eip-nat-gateway`

- Nhấn **Allocate**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image06.png)

3. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image07.png)

{{% notice note %}}
Elastic IP là địa chỉ IPv4 tĩnh được cấp bởi AWS để dùng cho NAT Gateway hoặc EC2. Việc gán tag giúp dễ quản lý.
{{% /notice %}}

#### Tạo NAT Gateway

1. Khởi tạo NAT gateway
- Chọn tab **NAT gateways** trong menu bên trái.
- Nhấn **Create NAT gateway**.

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image08.png)

2. Cấu hình NAT gateway
- Name: `natgw-foodapp`
- Subnet: **subnet-public-1**
- Elastic IP allocation ID: **eip-nat-gateway**
- Nhấn **Create NAT gateway**

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image09.png)

3. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.2-Gateway/image10.png)

{{% notice warning %}}
NAT Gateway **chỉ được tạo trong Public Subnet**. Nếu bạn chọn sai subnet (private), sẽ không hoạt động được.
{{% /notice %}}