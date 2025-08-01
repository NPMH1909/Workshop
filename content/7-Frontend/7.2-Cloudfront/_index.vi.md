---
title : "Tạo CloudFront Distribution"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 7.2. </b> "
---

Tạo CloudFront Distribution để phân phối nội dung tĩnh của frontend một cách nhanh chóng và bảo mật hơn thông qua mạng lưới CDN toàn cầu của AWS.

CloudFront sẽ giúp giảm độ trễ tải trang, bảo vệ ứng dụng với HTTPS, đồng thời cho phép kết hợp với S3 để triển khai frontend hiệu quả và linh hoạt hơn.

#### Tạo CloudFront Distribution

1. Khởi tạo CloudFront Distributions  
- Truy cập dịch vụ **CloudFront**  
- Chọn tab **Distributions**  
- Nhấn **Create distribution**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image00.png)

---

2. Cấu hình distribution  
- **Distribution name**: `orderingfood-static-frontend`  
- Chọn: **Single website or app**  
- Nhấn **Next**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image01.png)

- **Origin type**: Amazon S3  
- **S3 origin**: `foodapp-frontend-v1.s3.ap-southeast-1.amazonaws.com`  
- Tick chọn: **Allow private S3 bucket access to CloudFront - *Recommended***  
- Nhấn **Next**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image02.png)

- Chọn **Do not enable security protections**  
- Nhấn **Next**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image03.png)

- Kiểm tra lại thông tin cấu hình  
- Nhấn **Create distribution**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image04.png)

---

3. Cấu hình Default root object  
- Vào tab **General** của distribution vừa tạo  
- Nhấn **Edit**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image05.png)

- Tại trường **Default root object**, nhập: `index.html`  
- Nhấn **Save changes**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image06.png)
---
4. Tạo Origin  
- Vào tab **Origins**  
- Nhấn **Create origin**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image07.png)

- Tại **Origin domain**, chọn:  
  `foodapp-frontend-v1.s3-website-ap-southeast-1.amazonaws.com`  
- Nhấn **Create origin**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image08.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image09.png)

---

5. Cập nhật Behavior  
- Vào tab **Behaviors** của distribution  
- Chọn behavior và nhấn **Edit**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image10.png)

- Tại mục **Origin**, chọn lại:  
  `foodapp-frontend-v1.s3-website-ap-southeast-1.amazonaws.com`  
- Nhấn **Save changes**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image11.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image12.png)

{{% notice warning %}}
Nếu bạn không chọn đúng origin dạng `s3-website`, website sẽ báo lỗi `AccessDenied` do S3 mặc định không hỗ trợ giao diện web tĩnh qua API.
{{% /notice %}}

---

6. Kiểm tra hoạt động của CloudFront  
- Vào tab **General** của distribution  
- Sao chép **Domain name**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image13.png)

- Truy cập domain trên trình duyệt:  
  `https://d1d8ru89vhbyvx.cloudfront.net/`  

![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image14.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.2-Cloudfront/image15.png)
