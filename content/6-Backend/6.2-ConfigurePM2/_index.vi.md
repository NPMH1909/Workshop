---
title : "Thiết lập PM2"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 6.2. </b> "
---
Sau khi đã tạo EC2 instance và kết nối thành công, bước tiếp theo là triển khai mã nguồn backend và sử dụng **PM2** để quản lý tiến trình Node.js.

**PM2** là một process manager dành cho ứng dụng Node.js, giúp:

- Chạy ứng dụng ở chế độ nền (background)
- Tự động khởi động lại nếu EC2 reboot hoặc backend gặp lỗi
- Quản lý nhiều ứng dụng một cách dễ dàng

Trong phần này, ta sẽ:

- Clone mã nguồn từ GitHub vào EC2
- Cài đặt dependencies và tạo file `.env` cấu hình biến môi trường
- Chạy thử bằng `node server.js` để kiểm tra
- Cài đặt và cấu hình PM2 để ứng dụng tự động chạy mỗi khi EC2 khởi động lại

#### Thiết lập PM2

1. Kết nối đến EC2 instance
- Vào **EC2**, Chọn **Instances**
- Chọn instance `ec2-backend-foodapp`
- Nhấn **Connect**

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image00.png)

2. Kết nối bằng Session Manager
- Chọn tab **Session Manager**
- Nhấn **Connect**

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image01.png)

3. Cài đặt môi trường Node.js:
Chạy lần lượt các lệnh:
```bash
   sudo apt update
   sudo apt install -y curl
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install -y nodejs
```

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image02.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image03.png)

4. Cài đặt mã nguồn backend và dependencies

```bash
node -v 
cd /home/ssm-user
git clone https://github.com/NPMH1909/OrderingFood_Server.git foodapp-backend
cd foodapp-backend/
npm install
```

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image04.png)

5. Tạo file .env cấu hình biến môi trường
```bash
nano .env
```
![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image05.png)

6. Chạy server Node.js thủ công để kiểm tra
```bash
node server.js
```

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image06.png)


7.  Cài PM2 để quản lý tiến trình backend
```bash
npm install -g pm2
pm2 start server.js
pm2 save
pm2 startup
```

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image07.png)

