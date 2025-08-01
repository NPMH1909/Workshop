---
title : "Triển khai DocumentDB"
date :  "`r Sys.Date()`" 
weight : 5
chapter : false
pre : " <b> 5. </b> "
---
Amazon DocumentDB là dịch vụ cơ sở dữ liệu NoSQL tương thích MongoDB, được thiết kế để chạy trên AWS với khả năng mở rộng, tính sẵn sàng cao và quản lý đơn giản. Trong hệ thống FoodApp, DocumentDB đóng vai trò là nơi lưu trữ dữ liệu chính như:

- Thông tin người dùng
- Món ăn, đơn hàng
- Phản hồi đánh giá, thông báo,...

Việc sử dụng DocumentDB giúp backend dễ dàng thao tác với dữ liệu dạng document (JSON), phù hợp với ứng dụng có cấu trúc linh hoạt và khả năng phát triển nhanh.

Trong chương này, chúng ta sẽ triển khai DocumentDB theo các bước:

- Tạo Subnet Group để chỉ định nơi cluster sẽ được triển khai (trong Private Subnet)
- Tạo DocumentDB Cluster và gắn với VPC, SG, subnet, EC2 backend

Cluster sẽ hoạt động trong vùng mạng riêng và chỉ có EC2 backend được cấp quyền truy cập thông qua Security Group, đảm bảo an toàn và bảo mật cho toàn bộ dữ liệu.
 1. [Tạo Subnet Group](5.1-subnetgroup/)
 2. [Tạo Cluster](5.2-documentdb/)
