---
title : "Tạo VPC và Subnet"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 2.1. </b> "
---
Việc tạo VPC và các Subnet là bước nền tảng để thiết lập kiến trúc mạng cho hệ thống FoodApp. VPC giúp cô lập và kiểm soát các tài nguyên trong một không gian mạng riêng, còn các Subnet cho phép phân chia hạ tầng thành các vùng công khai (Public) và riêng tư (Private). Điều này đảm bảo tính bảo mật, mở rộng và tổ chức hợp lý cho các thành phần như EC2, ALB, DocumentDB,...

Trong phần này, ta sẽ tạo:
- 1 VPC với CIDR `10.0.0.0/16`
- 2 Public Subnet (cho ALB, EC2 public)
- 2 Private Subnet (cho DB, backend bảo mật)

#### Tạo VPC
1. Khởi tạo VPC
- Mở [**VPC Dashboard**](https://console.aws.amazon.com/vpc/home) trên AWS Console.  
- Chọn **Create VPC**.

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image00.png)

2. Cấu hình VPC
- **Resource to create**: chọn **VPC only**
- **Name tag**: nhập `vpc-foodapp`
- **IPv4 CIDR block**: `10.0.0.0/16`
- Nhấn **Create VPC** để hoàn tất.

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image01.png)

3. Kiểm tra kết quả
- Sau khi tạo, hệ thống sẽ hiển thị thông báo thành công VPC vừa tạo.

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image02.png)

#### Tạo Subnets

1. Khởi tạo subnet
- Mở **VPC Dashboard**, chọn tab **Subnets**.  
- Nhấn **Create subnet**

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image03.png)

2. Cấu hình subnet
- Public Subnet 1
  - VPC ID: Chọn **vpc-foodapp**
  - Subnet name: `subnet-public-1`
  - Availability Zone: **ap-southeast-1a**
  - IPv4 subnet CIDR block: `10.0.1.0/24`
  - Nhấn **Create subnet** 

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image04.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image05.png)

3. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image06.png)

Tương tự tạo Public Subnet 2, Private Subnet 1, Private Subnet 2
- Public Subnet 2
  - VPC ID: Chọn **vpc-foodapp**
  - Subnet name: `subnet-public-2`
  - Availability Zone: **ap-southeast-1b**
  - IPv4 subnet CIDR block: `10.0.2.0/24`

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image07.png)

- Private Subnet 1
  - VPC ID: Chọn **vpc-foodapp**
  - Subnet name: `subnet-private-1`
  - Availability Zone: **ap-southeast-1a**
  - IPv4 subnet CIDR block: `10.0.11.0/24`
  
![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image08.png)

- Private Subnet 2
  - VPC ID: Chọn **vpc-foodapp**
  - Subnet name: `subnet-private-2`
  - Availability Zone: **ap-southeast-1b**
  - IPv4 subnet CIDR block: `10.0.12.0/24`

![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image09.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.1-VPCandSubnets/image10.png)

{{% notice note %}}
Public Subnet là subnet sẽ được gán **Route Table có liên kết với Internet Gateway**, còn Private Subnet **không có route ra ngoài Internet**, dùng cho DB và backend cần bảo mật.
{{% /notice %}}