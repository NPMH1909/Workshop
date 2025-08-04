# Workshop Xây dựng hệ thống FoodApp với kiến trúc High Availability
1. Giới thiệu  
2. Chuẩn bị Hạ tầng AWS  
   - Tạo VPC và Subnet  
   - Tạo Internet Gateway, Elastic IP, NAT Gateway  
   - Tạo Route Tables  
   - Tạo Security Groups  
   - Tạo IAM Role EC2  
   - Tạo EC2 instance  
   - Tạo User IAM  
3. Lưu trữ hình ảnh với S3  
4. Thiết lập gửi email với Amazon SES  
5. Triển khai DocumentDB  
   - Tạo Subnet Group  
   - Tạo Cluster  
6. Triển khai Backend  
   - Cấu hình kết nối với AWS Services  
     - Kết nối Node.js với S3  
     - Kết nối Node.js với SES  
   - Thiết lập PM2  
   - Tạo Target Group  
   - Tạo Application Load Balancer  
   - Tạo AMI  
   - Tạo Launch Template  
   - Tạo Auto Scaling Group  
7. Triển khai Frontend và Logging  
   - Triển khai Frontend lên S3  
   - Tạo CloudFront Distribution  
   - Thiết lập Logging (Real-time & Standard)  
8. Dọn dẹp tài nguyên
