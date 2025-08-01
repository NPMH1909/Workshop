---
title : "Tạo IAM Role EC2"
date :  "`r Sys.Date()`" 
weight : 5 
chapter : false
pre : " <b> 2.5 </b> "
---
IAM Role là cách an toàn và linh hoạt để cấp quyền cho các dịch vụ AWS như EC2 mà không cần dùng Access Key/Secret Key. Việc gán IAM Role cho EC2 giúp backend có thể:

- Truy cập **Amazon DocumentDB** để đọc/ghi dữ liệu
- Gửi **log lên CloudWatch**
- Gửi **email qua Amazon SES**
- Giao tiếp với **SSM (AWS Systems Manager)** để dễ quản trị server qua AWS Console

Trong phần này, ta sẽ:

- Tạo một **Custom Policy** để cho phép EC2 truy vấn các thông tin cần thiết từ DocumentDB và các dịch vụ liên quan
- Gán policy đó cùng các quyền khác vào một **IAM Role dành cho EC2**
- Sử dụng IAM Role này khi khởi tạo EC2 backend sau này

#### Tạo Policies
1. Khởi tạo policy 
- Truy cập vào [**IAM**](https://console.aws.amazon.com/iam/home)
- Chọn tab **Policies** 
- Nhấn **Create policy**

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image00.png)
2. Cấu hình quyền truy cập cho policy
- Chọn tab **JSON**
- Dán đoạn cấu hình sau:
```json
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "DocumentDBAccess",
                "Effect": "Allow",
                "Action": [
                    "rds:DescribeDBClusters",
                    "rds:DescribeDBInstances",
                    "rds:DescribeDBSubnetGroups",
                    "rds:ListTagsForResource",
                    "cloudwatch:GetMetricData",
                    "cloudwatch:ListMetrics",
                    "cloudwatch:GetMetricStatistics",
                    "logs:DescribeLogStreams",
                    "logs:GetLogEvents",
                    "logs:FilterLogEvents",
                    "ec2:DescribeSecurityGroups",
                    "ec2:DescribeSubnets",
                    "ec2:DescribeVpcs"
                ],
                "Resource": "*"
            }
        ]
    }
```

{{% notice info %}}
Chỉ cần cấp quyền mô tả (Describe) cho RDS và EC2, không cần quyền ghi (Write), để đảm bảo principle of least privilege (nguyên tắc cấp quyền tối thiểu).
{{% /notice %}}

- Nhấn **Next**

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image01.png)
3. Đặt tên và tạo policy
- Nhập tên: `CustomDocumentDBAccess`
- Nhấn **Create policy**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image02.png)
4. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image03.png)

#### Tạo role
1. Khởi tạo IAM Role 
- Chọn tab **Roles** trong IAM
- Nhấn **Create role**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image04.png)
- Chọn **Trusted entity type** là `AWS service`
- Chọn **Use case** là `EC2`
- Nhấn **Next**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image05.png)
2. Gán các policy cần thiết cho role
- Tìm và chọn các policy :
   - `AmazonSSMManagedInstanceCore`
   - `CloudWatchAgentServerPolicy`
   - `AmazonS3FullAccess`
   - `CustomDocumentDBAccess`
   - `AmazonSESFullAccess`
{{% notice warning %}}
Nếu muốn giới hạn quyền S3 hoặc SES, bạn có thể tạo custom policy thay vì dùng FullAccess.
{{% /notice %}}

- Nhấn **Next**.

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image06.png)

3. Đặt tên và tạo role
- Nhập tên role: `EC2-Backend-FoodApp-Role`  
- Nhấn **Create role**  

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image07.png)
![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image08.png)
4. Kiểm tra kết quả  
- Hệ thống hiển thị thông báo thành công

![image.png](/foodapp-high-availability/images/2-Preparation/2.5-IAMRole/image09.png)
{{% notice note %}}
IAM Role này sẽ được gán cho EC2 backend khi khởi tạo ở bước tiếp theo để đảm bảo backend có thể giao tiếp an toàn với các dịch vụ như SES, S3, DocumentDB, CloudWatch.
{{% /notice %}}