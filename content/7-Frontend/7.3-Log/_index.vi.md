---
title : "Kích hoạt CloudFront Logging"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 7.3. </b> "
---

Để theo dõi hoạt động truy cập của người dùng vào frontend thông qua CloudFront, ta sẽ cấu hình **logging theo hai cơ chế**:

- **Standard Logging**: gửi log định kỳ vào Amazon S3  
- **Real-time Logging**: gửi log thời gian thực đến Kinesis Data Stream để xử lý và phân tích ngay lập tức
  
{{% notice info %}}
Trước khi thiết lập **Standard Logging**, bạn cần tạo sẵn một S3 bucket tên **foodapp-cloudfront-logs** để CloudFront ghi log.  
Cách tạo tương tự như bucket **orderingfood-images** trong [Lưu trữ hình ảnh với S3](3-imagestorage/).  
Bucket này sẽ là nơi lưu các file `.gz` chứa thông tin truy cập, dùng cho phân tích sau này.
{{% /notice %}}
---

#### Tạo Kinesis Data Stream

1. Khởi tạo Data Stream  
- Truy cập dịch vụ Kinesis từ AWS Console  
- Nhấn **Create data stream**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image00.png)

2. Cấu hình Data Stream  
- **Name**: `cloudfront-realtime-logs-stream`  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image01.png)

3. Hoàn tất tạo Data Stream  
- Nhấn **Create data stream**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image02.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image03.png)

{{% notice warning %}}
Kinesis Data Stream phải được tạo ở **cùng Region** với CloudFront (ví dụ: `ap-southeast-1`) và cần có quyền ghi (`PutRecord`) từ CloudFront. Nếu tạo bằng Console mặc định, quyền này sẽ được cấp tự động.
{{% /notice %}}

---

#### Thiết lập Logging cho CloudFront

1. Khởi tạo Real-time Log Configuration  
- Truy cập dịch vụ **CloudFront**  
- Chọn tab **Logs**  
- Chọn tab **Real-time log configurations**  
- Nhấn **Create configuration**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image04.png)

2. Cấu hình log và hoàn tất  
- **Name**: `realtimeLogFrontend`  
- **Sampling rate**: `100` (ghi 100% request)  
- **Chọn các trường sau trong danh sách Fields**:
  + `timestamp`
  + `c-ip`
  + `cs-method`
  + `cs-uri-stem`
  + `sc-status`
  + `cs(User-Agent)`
  + `cs(Referer)`
  + `time-to-first-byte`
  + `x-edge-result-type`
- **Endpoint**: chọn `cloudfront-realtime-logs-stream`  
- Nhấn **Create configuration**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image05.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image06.png)

{{% notice tip %}}
`Sampling rate = 100` nghĩa là ghi log cho toàn bộ request. Nếu website có lưu lượng lớn, bạn có thể giảm xuống `50` hoặc `10` để tiết kiệm chi phí.
{{% /notice %}}

---

3. Cấu hình Standard Log  
- Truy cập Distribution  
- Chọn tab **Logging**  
- Trong mục **Standard log destinations**, nhấn **Create a log delivery**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image07.png)

- **Deliver to**: chọn `Amazon S3`  
- **Destination S3 bucket**: `arn:aws:s3:::foodapp-cloudfront-logs`  
- Nhấn **Submit**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image08.png)

{{% notice warning %}}
Bucket S3 (`foodapp-cloudfront-logs`) phải bật quyền ghi log từ CloudFront. Đồng thời log sẽ được lưu dưới dạng `.gz`, vì vậy cần phải giải nén mới đọc được.
{{% /notice %}}

---

4. Gán Real-time Log Configuration  
- Trong mục **Attached real-time logs**, nhấn **Edit**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image09.png)

- Bật tùy chọn **Enable**  
- **Log configuration**: chọn `realtimeLogFrontend`  
- Nhấn **Save changes**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image10.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image11.png)

{{% notice info %}}
Bạn có thể bật/tắt Real-time hoặc Standard Logging bất kỳ lúc nào mà không ảnh hưởng đến hoạt động của CloudFront Distribution.
{{% /notice %}}
