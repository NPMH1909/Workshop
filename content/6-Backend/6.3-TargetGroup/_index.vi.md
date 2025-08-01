---
title : "Tạo Target Group"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 6.3. </b> "
---

Target Group là tập hợp các backend (ví dụ: EC2 instance) mà Load Balancer sẽ forward request đến. Đây là bước trung gian quan trọng để Load Balancer biết nên gửi request về đâu.

Trong hệ thống FoodApp, chúng ta sử dụng Target Group để:

- Liên kết Application Load Balancer (ALB) với EC2 backend
- Cấu hình cổng giao tiếp (5000) cho Node.js backend
- Thiết lập **Health Check** để ALB tự động kiểm tra trạng thái hoạt động của backend và chỉ gửi request đến các instance đang **healthy**

Việc thiết lập Target Group đúng cách sẽ đảm bảo hệ thống hoạt động ổn định, tự động loại bỏ các instance không còn phản hồi, và là tiền đề cho việc triển khai **Auto Scaling Group** ở bước sau.

---

#### Tạo Target Group

1. Khởi tạo Target Group  
- Mở giao diện **EC2** trên AWS Console  
- Chọn mục **Target Groups**  
- Nhấn **Create target group**  
  
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image00.png)

---

2. Cấu hình loại Target Group  
- Target type: chọn **Instances**  
- Nhập tên: `tg-backend`  
- Protocol: `HTTP`, Port: `5000`  
- VPC: chọn `vpc-foodapp`  
  
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image01.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image02.png)

---

3. Thiết lập Health Check  
- Protocol: `HTTP`  
- Path: `/menu/getall`  
- Port: `traffic port`  
- Success code: `200-299`  
- Nhấn **Next** để tiếp tục  

![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image03.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image04.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image05.png)

---

4. Hoàn tất tạo Target Group  
- Ở bước **Register targets**, chọn EC2 backend cần đưa vào nhóm  
- Nhấn **Include as pending below** để thêm vào  
- Nhấn **Create target group** để hoàn tất
    
![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image06.png)

---

5. Kiểm tra kết quả  
- Quay lại tab **Target Groups**, chọn `tg-backend`  
- Vào tab **Targets**, bạn sẽ thấy instance có trạng thái ban đầu là **Unused**

![image.png](/foodapp-high-availability/images/6-Backend/6.3-TargetGroup/image07.png)

{{% notice info %}}
Target Group sẽ chỉ bắt đầu thực hiện Health Check sau khi được liên kết với một Listener của Load Balancer. Trạng thái **Healthy** sẽ xuất hiện **sau khi** ALB gửi request thành công đến path `/menu/getall` và nhận mã phản hồi HTTP `200-299`.
{{% /notice %}}