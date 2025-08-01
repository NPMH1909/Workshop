---
title : "Tạo Auto Scaling Group"
date :  "`r Sys.Date()`" 
weight : 7
chapter : false
pre : " <b> 6.7. </b> "
---
Auto Scaling Group (ASG) là thành phần giúp hệ thống backend có khả năng **mở rộng tự động theo nhu cầu** và **tự phục hồi khi có sự cố**. Khi kết hợp với Launch Template và Application Load Balancer (ALB), ASG đảm bảo hệ thống luôn có đủ số lượng EC2 backend hoạt động và sẵn sàng xử lý lưu lượng.

Trong hệ thống FoodApp, Auto Scaling Group giúp:

- Tự động tạo EC2 mới từ Launch Template `lt-backend-foodapp` khi cần
- Đặt các EC2 vào 2 Private Subnet để tăng tính sẵn sàng (multi-AZ)
- Tự động gắn các EC2 vào Target Group `tg-backend` của ALB
- Tự động kiểm tra trạng thái hoạt động thông qua Health Check của ALB

Phần này là bước hoàn thiện cho kiến trúc **Highly Available Web Application**, đảm bảo backend luôn có thể mở rộng, chịu lỗi và sẵn sàng hoạt động 24/7.

#### Tạo Auto Scaling Groups

1. Khởi tạo Auto Scaling group
- Truy cập AWS EC2 Console
- Chọn tab Auto Scaling groups
- Nhấn **Create Auto Scaling group**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image00.png)

2. Cấu hình cơ bản

- Name: `asg-backend-foodapp`
- Launch template: **lt-backend-foodapp**
- Chọn version mới nhất 
- Nhấn **Next**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image01.png)

3. Cấu hình mạng

- VPC: **vpc-foodapp**  
- Availability zones & subnets:
   - **subnet-private-1**
   - **subnet-private-2**
- Nhấn **Next**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image02.png)

4. Gắn Load Balancer
- Load balancing: **Attach to an existing load balancer**  
- Existing target group: **tg-backend**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image03.png)

- Bật tùy chọn: **Turn on Elastic Load Balancing health checks**  
- Nhấn **Skip to review**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image04.png)

5. Tạo Auto Scaling Group
- Nhấn **Create Auto Scaling group**

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image05.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image06.png)

6. Kiểm tra kết quả
- Vào tab **Instances**, bạn sẽ thấy một EC2 instance mới được Auto Scaling Group (ASG) tự động tạo ra dựa trên Launch Template.

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image07.png)

- Truy cập **Target Group**, chọn tab **Targets** để kiểm tra trạng thái Health Check. Đảm bảo rằng instance đang hiển thị trạng thái healthy để xác nhận backend hoạt động bình thường.

![image.png](/foodapp-high-availability/images/6-Backend/6.7-AutoScalingGroup/image08.png)

{{% notice note %}}
Bạn có thể mất 1–2 phút để trạng thái chuyển từ `initial` sang `healthy`. Hãy kiên nhẫn.
{{% /notice %}}