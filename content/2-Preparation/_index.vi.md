---
title : "Chuẩn bị Hạ tầng AWS"
date :  "`r Sys.Date()`" 
weight : 2 
chapter : false
pre : " <b> 2. </b> "
---
Trước khi triển khai các thành phần backend và frontend của hệ thống FoodApp, chúng ta cần thiết lập một hạ tầng mạng an toàn và chuẩn hóa trên AWS. Chương này sẽ hướng dẫn từng bước cấu hình các thành phần mạng quan trọng để đảm bảo hệ thống có thể mở rộng, bảo mật và hoạt động ổn định.

Các thành phần được thiết lập bao gồm:

- **VPC và Subnet:** Tạo môi trường mạng riêng biệt, phân chia Public và Private subnet theo vùng sẵn có (AZ).
- **Internet Gateway và NAT Gateway:** Thiết lập kết nối Internet cho các thành phần trong Public và Private subnet.
- **Route Table:** Xác định đường đi của lưu lượng mạng đến các gateway tương ứng.
- **Security Groups:** Cấu hình tường lửa cấp instance để giới hạn truy cập vào các dịch vụ EC2, ALB, DocumentDB,...
- **IAM Role:** Cấp quyền cho EC2 truy cập các dịch vụ AWS như S3, SES, CloudWatch và DocumentDB.
- **EC2 Instance:** Tạo máy chủ backend để xử lý API, giao tiếp với các dịch vụ AWS khác.

Sau khi hoàn tất chương này, bạn sẽ có một kiến trúc mạng cơ bản làm nền tảng cho toàn bộ hệ thống được triển khai phía sau.
 1. [Tạo VPC và Subnet](2.1-vpcandsubnets/)
 2. [Tạo Internet Gateway, Elastic IP, NAT Gateway](2.2-gateway/)
 3. [Tạo Route Tables](2.3-routetables/)
 4. [Tạo Security Groups](2.4-securitygroups/)
 5. [Tạo IAM Role EC2](2.5-iamrole/)
 6. [Tạo EC2 Instance](2.6-ec2instance/)
