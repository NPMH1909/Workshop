---
title : "Tạo Route Tables"
date :  "`r Sys.Date()`" 
weight : 3 
chapter : false
pre : " <b> 2.3. </b> "
---
Route Table (bảng định tuyến) giúp xác định đường đi của lưu lượng mạng trong VPC. Mỗi subnet phải được gắn với một Route Table để biết nên gửi traffic ra đâu.

Trong kiến trúc FoodApp, chúng ta cần tạo hai loại bảng định tuyến:

- **Route Table cho Public Subnet:** cho phép các subnet công khai truy cập trực tiếp Internet thông qua Internet Gateway 
- **Route Table cho Private Subnet:** cho phép các subnet riêng tư gửi request ra Internet thông qua NAT Gateway , đồng thời vẫn giữ được tính bảo mật.

Phần này sẽ hướng dẫn bạn tạo và cấu hình cả hai bảng định tuyến, cũng như gắn chúng với các subnet tương ứng.

#### Route Table cho Public Subnet

1. Khởi tạo Route table
- Trong tab **Route tables** trong menu bên trái
- Nhấn **Create route table**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image00.png)

2. Cấu hình Route table

- Name: `rtb-public-foodapp`
- VPC: **vpc-foodapp**
- Nhấn **Create route table**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image01.png)

3. Thêm route
- Trong tab **Routes**, chọn **Edit routes**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image02.png)

- Nhấn **Add route**
- Destination: **0.0.0.0/0**
- Internet Gateway: **igw-foodapp**
- Nhấn **Save changes**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image03.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image04.png)

4. Gắn Subnet
- Chọn tab **Subnet associations**
- Nhấn **Edit subnet associations**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image05.png)

- Chọn:
  + **subnet-public-1**
  + **subnet-public-2**
- Nhấn **Save associations**

 ![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image06.png)
 ![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image07.png)


#### Route Table cho Private Subnet

1. Khởi tạo Route table
- Chọn tab **Route tables** trong menu bên trái.
- Nhấn **Create route table**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image08.png)

2. Cấu hình Route table
- Name:  `rtb-private-foodapp`
- VPC: **vpc-foodapp**
- Nhấn **Create route table**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image09.png)

3. Thêm route
- Chọn tab **Routes**
- Nhấn **Edit routes**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image10.png)

- Nhấn **Add route**
- Destination: **0.0.0.0/0**
- NAT Gateway: **natgw-foodapp**
- Nhấn **Save changes**

![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image11.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image12.png)

4. Gắn Subnet

- Chọn tab **Subnet associations**
- Nhấn **Edit subnet associations**
  
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image13.png)
- Chọn:
  + **subnet-private-1**
  + **subnet-private-2**
- Nhấn **Save associations**
 
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image14.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.3-RouteTables/image15.png)

{{% notice note %}}
Việc chia subnet ra riêng cho public và private giúp hệ thống của bạn dễ mở rộng và bảo mật tốt hơn, đặc biệt khi triển khai auto scaling hoặc multi-tier.
{{% /notice %}}