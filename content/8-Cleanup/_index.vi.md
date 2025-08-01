+++
title = "Dọn dẹp tài nguyên  "
date = 2021
weight = 8
chapter = false
pre = "<b>8. </b>"
+++

Chúng ta sẽ tiến hành các bước sau để xóa các tài nguyên chúng ta đã tạo trong bài thực hành này.

#### Xóa Distribute

1. Chọn distribution
2. Nhấn **Disable**

![image](/foodapp-high-availability/images/8-Cleanup/distribute00.png)

3. Xác nhận **Disable**

![image](/foodapp-high-availability/images/8-Cleanup/distribute01.png)

4. Nhấn **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/distribute02.png)

5. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/distribute03.png)

#### Xóa Data stream
1. Chọn data stream
2. Nhấn **Actions**
3. Chọn **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/stream00.png)

4. Nhập `delete`
5. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/stream01.png)

#### Xóa S3 bucket
1. Chọn bucket
2. Nhấn **Empty**

![image](/foodapp-high-availability/images/8-Cleanup/s300.png)

3. Nhập `permanently delete`
4. Xác nhận **Empty**

![image](/foodapp-high-availability/images/8-Cleanup/s301.png)

5. Nhấn **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/s302.png)

6. Nhập tên bucket
7. Xác nhận **Delete bucket**

![image](/foodapp-high-availability/images/8-Cleanup/s303.png)

#### Xóa Auto Scaling group
1. Chọn ASG
2. Nhấn **Actions**
3. Chọn **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/asg00.png)

4. Nhập `delete`
5. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/asg01.png)

#### Xóa Launch template
1. Chọn launch template
2. Nhấn **Actions**
3. Chọn **Delete template**

![image](/foodapp-high-availability/images/8-Cleanup/lt00.png)

4. Nhập `delete`
5. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/lt01.png)

#### Xóa Amazon Machine Image
1. Chọn AMI
2. Nhấn **Actions**
3. Chọn **Disable AMI**

![image](/foodapp-high-availability/images/8-Cleanup/ami00.png)

4. Xác nhận **Disable AMI**

![image](/foodapp-high-availability/images/8-Cleanup/ami01.png)

#### Xóa Elastic Load balancer
1. Chọn load balancer
2. Nhấn **Actions**
3. Chọn **Delete load balancer**

![image](/foodapp-high-availability/images/8-Cleanup/alb00.png)

4. Nhập `confirm`
5. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/alb01.png)

#### Xóa Target group
1. Chọn target group
2. Nhấn **Actions**
3. Chọn **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/tg00.png)

4. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/tg01.png)

#### Xóa DocumentDB cluster
1. Chọn cluster
2. Nhấn **Actions**
3. Chọn **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/db00.png)

4. Chọn **No**
5. Xác nhận **I acknowledge that upon cluster deletion**
6. Nhập `delete entire cluster`
7. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/db01.png)

#### Xóa Subnet group
1. Chọn subnet group
2. Nhấn **Actions**
3. Chọn **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/subgroup00.png)

4. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/subgroup01.png)

#### Xóa EC2 Instance
1. Chọn instance
2. Nhấn **Instance state**
3. Chọn **Terminate instance**

![image](/foodapp-high-availability/images/8-Cleanup/ec200.png)

4. Xác nhận **Terminate**

![image](/foodapp-high-availability/images/8-Cleanup/ec201.png)

#### Xóa NAT gateway
1. Chọn nat gateway
2. Nhấn **Instance state**
3. Chọn **Terminate instance**

![image](/foodapp-high-availability/images/8-Cleanup/ngw00.png)

4.Xác nhận **Terminate**

![image](/foodapp-high-availability/images/8-Cleanup/ngw01.png)

#### Xóa Route table
1. Chọn route table
2. Nhấn **Actions**
3. Chọn **Edit subnet associations**

![image](/foodapp-high-availability/images/8-Cleanup/rtb00.png)

4. Bỏ chọn tất cả subnet
5. Nhấn **Save associations**

![image](/foodapp-high-availability/images/8-Cleanup/rtb01.png)

6. Nhấn **Actions**
7. Chọn **Delete route table**

![image](/foodapp-high-availability/images/8-Cleanup/rtb02.png)

8. Nhập `delete`
9. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/rtb03.png)

#### Xóa Internet gateway
1. Chọn internet gateway
2. Nhấn **Actions**
3. Chọn **Detach from VPC**

![image](/foodapp-high-availability/images/8-Cleanup/igw00.png)

4. Xác nhận **Detach internet gateway**

![image](/foodapp-high-availability/images/8-Cleanup/igw01.png)

5. Nhấn **Actions**
6. Chọn **Delete internet gateway**

![image](/foodapp-high-availability/images/8-Cleanup/igw02.png)

7. Nhập `delete`
8. Xác nhận **Delete internet gateway**

![image](/foodapp-high-availability/images/8-Cleanup/igw03.png)

#### Xóa Elastic IP address
1. Chọn eip
2. Nhấn **Actions**
3. Chọn **Release Elastic IP addresses**

![image](/foodapp-high-availability/images/8-Cleanup/eip00.png)

4. Xác nhận **Release**

![image](/foodapp-high-availability/images/8-Cleanup/eip01.png)

#### Xóa Subnet
1. Chọn subnet
2. Nhấn **Actions**
3. Chọn **Delete subnet**

![image](/foodapp-high-availability/images/8-Cleanup/subnet00.png)

4. Nhập `delete`
5. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/subnet01.png)

#### Xóa VPC
1. Chọn VPC
2. Nhấn **Actions**
3. Chọn **Delete VPC**

![image](/foodapp-high-availability/images/8-Cleanup/vpc00.png)

4. Nhập `delete`
5. Xác nhận **Delete**

![image](/foodapp-high-availability/images/8-Cleanup/vpc01.png)
