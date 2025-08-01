---
title : "Giới thiệu"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 1. </b> "
---

Tài liệu này hướng dẫn triển khai hệ thống **FoodApp – Web đặt đồ ăn** trên nền tảng điện toán đám mây AWS theo kiến trúc **Highly Available** và **Auto Scaling**. Mục tiêu là xây dựng một hệ thống:

- **Có khả năng mở rộng tự động** khi lưu lượng tăng
- **Luôn sẵn sàng (high availability)**, đảm bảo uptime
- **Theo dõi, log truy cập theo thời gian thực**
- **Chi phí tối ưu** với các dịch vụ trả theo mức sử dụng

#### Mục tiêu triển khai
- Frontend được phục vụ từ Amazon S3 và CloudFront để tối ưu tốc độ truy cập
- Backend Node.js triển khai trên EC2, mở rộng tự động bằng Auto Scaling Group
- Dữ liệu lưu trữ trong Amazon DocumentDB (tương thích MongoDB)
- Ảnh lưu trữ trong Amazon S3
- Gửi email xác thực, đơn hàng qua Amazon SES
- Theo dõi **log truy cập frontend** bằng CloudFront Real-time Logging qua **Kinesis Data Stream**

#### Kiến trúc tổng thể bao gồm:
- **Frontend**: S3 Static Website Hosting + CloudFront CDN  
- **Backend Node.js**: EC2 + PM2, mở rộng qua Auto Scaling Group  
- **Database**: Amazon DocumentDB  
- **Lưu trữ ảnh**: Amazon S3  
- **Email service**: Amazon SES  
- **Log & Monitoring**:  
  + **CloudFront Real-time Logging**  
  + **Kinesis Data Stream**  
  + **CloudWatch (cho backend)**

#### Các dịch vụ AWS sử dụng
- **Networking**:  
  + Amazon VPC, Subnet, Route Table  
  + Internet Gateway, NAT Gateway  
  + Security Groups

- **Compute**:  
  + Amazon EC2, Launch Template  
  + Auto Scaling Group

- **Storage & CDN**:  
  + Amazon S3  
  + Amazon CloudFront

- **Database**:  
  + Amazon DocumentDB (MongoDB compatible)

- **Messaging & Logging**:  
  + Amazon SES  
  + Amazon Kinesis Data Stream  
  + CloudFront Real-time Logging  
  + CloudWatch Logs

- **IAM & Security**:  
  + IAM Role, IAM Policies  
  + Security Groups

#### Mã nguồn tham khảo

Bạn có thể sử dụng mã nguồn mẫu tại:

- **Backend Node.js**: [OrderingFood_Server](https://github.com/NPMH1909/OrderingFood_Server)  
- **Frontend ReactJS**: [OrderingFood-Client](https://github.com/NPMH1909/OrderingFood-Client)

{{% notice tip %}}
Tài liệu này thiết kế theo từng **bước triển khai thực tế**, từ cấu hình hạ tầng, tạo VPC, đến deploy ứng dụng, cấu hình log real-time và tối ưu hệ thống.
{{% /notice %}}
