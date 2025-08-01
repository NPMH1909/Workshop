---
title : "Xây dựng hệ thống FoodApp với kiến trúc High Availability"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
---
# Xây dựng hệ thống FoodApp với kiến trúc High Availability

#### Tổng quan

Trong bài lab này, chúng ta sẽ xây dựng **hệ thống FoodApp** được triển khai trên AWS theo kiến trúc **multi-tier, highly available, auto scalable**

![Architecture Diagram](/foodapp-high-availability/images/Architecture.png) 

#### Nội dung

 1. [Giới thiệu](1-introduction/)
 2. [Chuẩn bị Hạ tầng AWS](2-preparation/)
 3. [Lưu trữ hình ảnh với S3](3-imagestorage/)
 4. [Thiết lập gửi email với Amazon SES](4-emailsending/)
 5. [Triển khai DocumentDB](5-documentdb/)
 6. [Triển khai Backend](6-backend/)
 7. [Triển khai Frontend và cấu hình CloudFront Logging](7-frontend/)
 8. [Dọn dẹp tài nguyên](8-cleanup/)