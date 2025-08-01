---
title : "Enable CloudFront Logging"
date :  "`r Sys.Date()`" 
weight : 3
chapter : false
pre : " <b> 7.3. </b> "
---

To monitor user access activity to the frontend through CloudFront, we will configure **logging using two mechanisms**:

- **Standard Logging**: periodically sends logs to Amazon S3  
- **Real-time Logging**: sends real-time logs to Kinesis Data Stream for immediate processing and analysis

{{% notice info %}}
Before setting up **Standard Logging**, you need to create an S3 bucket named **foodapp-cloudfront-logs** for CloudFront to write logs to.  
The creation process is similar to the **orderingfood-images** bucket in [Image Storage with S3](3-imagestorage/).  
This bucket will store `.gz` files containing access information, used for later analysis.
{{% /notice %}}

---

#### Create Kinesis Data Stream

1. Initialize the Data Stream  
- Access the **Kinesis** service from AWS Console  
- Click **Create data stream**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image00.png)

2. Configure the Data Stream  
- **Name**: `cloudfront-realtime-logs-stream`  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image01.png)

3. Complete creation of the Data Stream  
- Click **Create data stream**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image02.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image03.png)

{{% notice warning %}}
The Kinesis Data Stream must be created in the **same Region** as CloudFront (e.g., `ap-southeast-1`) and needs **write permission (`PutRecord`)** from CloudFront. If created using the Console, this permission is granted automatically.
{{% /notice %}}


#### Configure Logging for CloudFront

1. Initialize Real-time Log Configuration  
- Go to the **CloudFront** service  
- Select the **Logs** tab  
- Go to **Real-time log configurations**  
- Click **Create configuration**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image04.png)

2. Configure the log and complete setup  
- **Name**: `realtimeLogFrontend`  
- **Sampling rate**: `100` (log 100% of requests)  
- **Select the following fields from the list**:
  + `timestamp`
  + `c-ip`
  + `cs-method`
  + `cs-uri-stem`
  + `sc-status`
  + `cs(User-Agent)`
  + `cs(Referer)`
  + `time-to-first-byte`
  + `x-edge-result-type`
- **Endpoint**: select `cloudfront-realtime-logs-stream`  
- Click **Create configuration**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image05.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image06.png)

{{% notice tip %}}
`Sampling rate = 100` means logging every request. If your website has high traffic, consider reducing it to `50` or `10` to save cost.
{{% /notice %}}


3. Configure Standard Log  
- Go to your Distribution  
- Select the **Logging** tab  
- Under **Standard log destinations**, click **Create a log delivery**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image07.png)

- **Deliver to**: choose `Amazon S3`  
- **Destination S3 bucket**: `arn:aws:s3:::foodapp-cloudfront-logs`  
- Click **Submit**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image08.png)

{{% notice warning %}}
The S3 bucket (`foodapp-cloudfront-logs`) must allow write access from CloudFront. Logs are stored in `.gz` format, so you need to decompress them to read.
{{% /notice %}}


4. Attach Real-time Log Configuration  
- Under **Attached real-time logs**, click **Edit**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image09.png)

- Enable the **Enable** option  
- **Log configuration**: choose `realtimeLogFrontend`  
- Click **Save changes**  

![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image10.png)
![image.png](/foodapp-high-availability/images/7-Frontend/7.3-Logging/image11.png)

{{% notice info %}}
You can enable/disable Real-time or Standard Logging at any time without affecting the operation of the CloudFront Distribution.
{{% /notice %}}
