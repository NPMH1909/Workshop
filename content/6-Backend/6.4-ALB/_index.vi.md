---
title : "Tạo Application Load Balancer"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 6.4. </b> "
---

Application Load Balancer (ALB) là thành phần chịu trách nhiệm **phân phối lưu lượng HTTP/HTTPS** từ người dùng đến các EC2 backend, đảm bảo hệ thống **ổn định, mở rộng** và **có khả năng tự động loại bỏ các instance không phản hồi**.

Trong hệ thống FoodApp, ALB giúp:

- Nhận request từ Internet qua cổng 80 (HTTP)
- Chuyển tiếp request đến các EC2 instance trong Target Group `tg-backend`
- Kết hợp với Health Check để chỉ gửi request đến các backend "healthy"
- Là đầu mối duy nhất người dùng truy cập, giúp backend có thể triển khai trong subnet riêng tư

Phần này sẽ hướng dẫn bạn tạo một **Application Load Balancer `alb-foodapp`**, gắn với VPC `vpc-foodapp`, hoạt động trên 2 Public Subnet, sử dụng Security Group `SG-ALB` và liên kết với Target Group đã tạo trước đó.

---

#### Tạo Certificate

1. Khởi tạo yêu cầu cấp chứng chỉ
- Mở AWS Console và tìm kiếm **Certificate Manager**.
- Tại tab **List certificates**, chọn nút **Request** để tạo mới.

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image00.png)

2. Nhập thông tin tên miền cần cấp chứng chỉ
- Tại mục **Fully qualified domain name**, nhập:  
   `food.npmhfoodapp.online`
- Giữ mặc định các tùy chọn:
   - **Allow export**: chọn `Disable export`
   - **Validation method**: chọn `DNS validation – recommended`
   - **Key algorithm**: `RSA 2048`
- Nhấn **Request** để tiếp tục gửi yêu cầu.

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image01.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image02.png)

3. Lấy thông tin xác thực DNS
- Trạng thái sẽ là **Pending validation**
- Sao chép giá trị:
   - **CNAME name**
   - **CNAME value**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image03.png)

4. Thêm bản ghi DNS tại trang quản lý tên miền (TenTen.vn)
- Truy cập địa chỉ: [https://domain.tenten.vn](https://domain.tenten.vn)
- Thêm bản ghi CNAME:
   - **Loại**: `CNAME`
   - **Tên (Name)**: dán `CNAME name`
   - **Giá trị (Value)**: dán `CNAME value`
- Nhấn **Lưu** để hoàn tất

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image04.png)

5. Chờ xác thực thành công
- Quay lại giao diện ACM
- Trạng thái sẽ đổi từ **Pending validation** sang **Issued**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image05.png)

---

#### Tạo Load Balancer

1. Khởi tạo Load Balancer
- Truy cập dịch vụ EC2
- Trong menu bên trái, chọn **Load Balancers**
- Nhấn **Create load balancer**
- Tại phần loại Load Balancer, chọn **Application Load Balancer (ALB)** và nhấn **Create**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image06.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image07.png)

2. Cấu hình cơ bản
- Đặt tên: `alb-foodapp`
- Scheme: chọn `Internet-facing`
- IP address type: chọn `IPv4`

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image08.png)

3. Thiết lập mạng (Network Mapping)
- Chọn VPC: `vpc-foodapp`
- Chọn 2 Subnet công khai ở 2 Availability Zone:
   - `subnet-public-1` (10.0.1.0/24)
   - `subnet-public-2` (10.0.2.0/24)
- Chọn Security Group: `SG-ALB` (cho phép cổng 443)

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image09.png)

4. Cấu hình HTTPS Listener
- Protocol: chọn `HTTPS`
- Port: `443`
- Default action: chuyển tiếp tới Target Group `tg-backend` (port 5000)
- Chọn chứng chỉ SSL:
   - Certificate source: `From ACM`
   - Certificate: `food.npmhfoodapp.online`
   - Security policy: `ELBSecurityPolicy-TLS13-1-2-Res-2021-06 (recommended)`

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image10.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image11.png)

5. Xem lại và tạo Load Balancer
- Kiểm tra toàn bộ cấu hình tại trang **Review**
- Nhấn **Create load balancer**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image12.png)

6. Ghi nhận tên DNS của Load Balancer
- Sau khi tạo thành công, ghi lại giá trị DNS, ví dụ:  
   `alb-foodapp-465071925.ap-southeast-1.elb.amazonaws.com`

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image13.png)

7. Cập nhật bản ghi DNS tại TenTen.vn
- Truy cập trang quản lý domain: [https://domain.tenten.vn](https://domain.tenten.vn)
- Thêm bản ghi CNAME:
   - **Tên**: `food`
   - **Loại**: `CNAME`
   - **Giá trị**: `alb-foodapp-465071925.ap-southeast-1.elb.amazonaws.com`
- Nhấn **Lưu**

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image14.png)

{{% notice info %}}
Thời gian cập nhật DNS có thể mất vài phút đến vài giờ để có hiệu lực toàn cầu.
{{% /notice %}}

8. Truy cập trang web theo domain đã cấu hình:
- Địa chỉ: `https://food.npmhfoodapp.online`
- Trình duyệt sẽ kết nối qua ALB sử dụng giao thức HTTPS và chuyển tiếp đến backend

![image.png](/foodapp-high-availability/images/6-Backend/6.4-ALB/image16.png)
