---
title : "Triển khai Frontend và cấu hình CloudFront Logging"
date :  "`r Sys.Date()`" 
weight : 7
chapter : false
pre : " <b> 7. </b> "
---

Sau khi backend đã được triển khai đầy đủ với khả năng mở rộng và giám sát, bước tiếp theo là triển khai giao diện người dùng (frontend) để người dùng có thể tương tác với hệ thống.

Trong chương này, chúng ta sẽ thực hiện các bước triển khai frontend hoàn chỉnh bao gồm:

- Triển khai mã nguồn frontend lên **Amazon S3** sử dụng Static Website Hosting
- Tạo **CloudFront Distribution** để tăng tốc và bảo mật truy cập
- Kích hoạt **CloudFront Logging** để theo dõi hoạt động truy cập theo thời gian thực và định kỳ

Sau chương này, bạn sẽ có một frontend được triển khai công khai, tối ưu hiệu suất, giám sát đầy đủ và có thể tích hợp trọn vẹn với hệ thống backend qua Load Balancer.
 1. [Triển khai frontend lên Amazon S3](7.1-s3static/)
 2. [Tạo CloudFront Distribution](7.2-cloudfront/)
 3. [Kích hoạt CloudFront Logging](7.3-log/)