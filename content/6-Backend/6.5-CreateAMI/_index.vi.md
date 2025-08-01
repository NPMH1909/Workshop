---
title : "Tạo Amazon Machine Image"
date :  "`r Sys.Date()`" 
weight : 5
chapter : false
pre : " <b> 6.5. </b> "
---
Sau khi đã cài đặt và cấu hình đầy đủ backend trên EC2 (bao gồm mã nguồn, file `.env`, PM2,...), bước tiếp theo là tạo một bản sao lưu toàn bộ hệ thống hiện tại dưới dạng **Amazon Machine Image (AMI)**.

**AMI** sẽ chứa đầy đủ hệ điều hành, ứng dụng backend và các cấu hình hiện tại của EC2. Việc tạo AMI cho phép:

- Triển khai nhiều EC2 backend giống nhau trong Auto Scaling Group (ASG)
- Đảm bảo tất cả instance backend đều có cùng cấu hình
- Giảm thời gian cài đặt lại backend thủ công mỗi khi mở rộng hệ thống

Trong phần này, chúng ta sẽ tạo AMI `ami-backend-foodapp` từ instance `ec2-backend-foodapp` để chuẩn bị cho bước tiếp theo là tạo Launch Template và Auto Scaling Group.

#### Tạo AMIs

1. Khởi tạo AMI
- Truy cập AWS EC2 Console, chọn tab **Instances** từ menu bên trái. 
- Chọn instance `ec2-backend-foodapp` đang chạy.
- Nhấn vào nút **Actions**, chọn **Image and templates**, sau đó chọn **Create image**.

![image.png](/foodapp-high-availability/images/6-Backend/6.5-CreateAMI/image00.png)

2. Nhập thông tin và tạo AMI
- Tại màn hình **Create image**, nhập tên AMI là `ami-backend-foodapp`. 
- Nhấn **Create image**.

![image.png](/foodapp-high-availability/images/6-Backend/6.5-CreateAMI/image01.png)

3. Kiểm tra tiến trình tạo AMI
- Sau khi tạo, AMI sẽ xuất hiện trong tab **AMIs**. Trạng thái ban đầu là "Pending", sau vài phút sẽ chuyển sang "Available".

![image.png](/foodapp-high-availability/images/6-Backend/6.5-CreateAMI/image02.png)
