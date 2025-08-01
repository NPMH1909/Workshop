---
title : "Thiết lập gửi email với Amazon SES"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 4. </b> "
---
Amazon SES (Simple Email Service) là dịch vụ gửi email linh hoạt, bảo mật và có khả năng mở rộng, được dùng phổ biến trong các hệ thống web. Trong FoodApp, Amazon SES sẽ được dùng để gửi các email như:

- Xác nhận đơn hàng
- Gửi hóa đơn điện tử
- Gửi mã OTP hoặc thông báo hệ thống

Trước khi có thể gửi email từ ứng dụng, chúng ta cần **xác thực địa chỉ email gửi đi** trong SES để đảm bảo an toàn và uy tín. Phần này sẽ hướng dẫn bạn tạo một email identity, xác minh địa chỉ email và chuẩn bị tích hợp SES vào backend.

#### Thiết lập Identity Amazon SES

1. Tạo Identity
- Vào dịch vụ **Amazon SES** từ giao diện AWS Console
- Trong tab **Identities**, chọn **Create Identity**  

![image.png](/foodapp-high-availability/images/4-EmailSending/image00.png)

2. Cấu hình identity
- Identity type: **Email address**
- Nhập Email address
- Nhấn **Create identity**

![image.png](/foodapp-high-availability/images/4-EmailSending/image01.png)
![image.png](/foodapp-high-availability/images/4-EmailSending/image02.png)

3. **Xác thực địa chỉ email**
- Kiểm tra email và truy cập link được cung cấp để xác thực

![image.png](/foodapp-high-availability/images/4-EmailSending/image03.png)


- Sau khi xác minh thành công, trạng thái **Identity status** sẽ chuyển sang **Verified**  

![image.png](/foodapp-high-availability/images/4-EmailSending/image04.png)


{{% notice warning %}}
Trong giai đoạn đầu, SES hoạt động ở **Sandbox Mode** – nghĩa là bạn chỉ có thể gửi email tới các địa chỉ đã được xác thực. Nếu muốn gửi email cho khách hàng thực tế, bạn cần gửi **request nâng cấp lên Production**.
{{% /notice %}}