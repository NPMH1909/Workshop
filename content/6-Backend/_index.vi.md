---
title : "Triển khai Backend"
date :  "`r Sys.Date()`" 
weight : 6
chapter : false
pre : " <b> 6. </b> "
---
Chương này hướng dẫn triển khai **backend của hệ thống FoodApp** trên Amazon EC2 theo kiến trúc **High Availability**. Backend sẽ được triển khai theo từng bước cụ thể để đảm bảo:

- Có thể mở rộng tự động khi lưu lượng tăng (Auto Scaling)
- Luôn sẵn sàng hoạt động nhờ Load Balancer và Health Check
- Có khả năng giám sát và phục hồi khi gặp sự cố

Các bước trong chương này bao gồm:

- Cài đặt backend với PM2
- **Tạo Target Group & Application Load Balancer (ALB)** để phân phối request
- **Tạo AMI & Launch Template** giúp khởi tạo các backend EC2 mới dễ dàng
- **Tạo Auto Scaling Group (ASG)** để đảm bảo hệ thống backend luôn có số lượng instance phù hợp

Sau khi hoàn thành chương này, bạn sẽ có một hệ thống backend Node.js chạy trong môi trường AWS có khả năng mở rộng và tự phục hồi mạnh mẽ.
 1. [Cấu hình kết nối với AWS Services](6.1-ConnectService/)
 2. [Thiết lập PM2](6.2-ConfigurePM2/)
 3. [Tạo Target Group](6.3-TargetGroup/)
 4. [Tạo Application Load Balancer](6.4-ALB/)
 5. [Tạo Ami](6.5-CreateAMI/)
 6. [Tạo Launch Template](6.6-launchtemplate/)
 7. [Tạo Auto Scaling Group](6.7-autoscalinggroup/)
