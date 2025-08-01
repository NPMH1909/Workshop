---
title : "PM2 Setup"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 6.2. </b> "
---

After successfully creating and connecting to the EC2 instance, the next step is to deploy the backend source code and use **PM2** to manage the Node.js process.

**PM2** is a process manager for Node.js applications that helps:

- Run the application in the background  
- Automatically restart if the EC2 instance reboots or the backend crashes  
- Easily manage multiple applications  

In this section, we will:

- Clone the source code from GitHub into the EC2 instance  
- Install dependencies and create the `.env` file with environment variables  
- Run the app manually using `node server.js` to verify it  
- Install and configure PM2 so the app auto-starts on EC2 boot  

#### Setup PM2

1. Connect to the EC2 instance  
- Go to **EC2**, select **Instances**  
- Choose the instance `ec2-backend-foodapp`  
- Click **Connect**

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image00.png)

2. Use Session Manager  
- Select the **Session Manager** tab  
- Click **Connect**

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image01.png)

3. Install Node.js environment:  
Run the following commands one by one:

```bash
   sudo apt update
   sudo apt install -y curl
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt install -y nodejs
```

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image02.png)
![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image03.png)

4. Install backend source code and dependencies 

```bash
node -v 
cd /home/ssm-user
git clone https://github.com/NPMH1909/OrderingFood_Server.git foodapp-backend
cd foodapp-backend/
npm install
```

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image04.png)

5. Create .env file to configure environment variables
```bash
nano .env
```
![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image05.png)

6. Run the Node.js server manually to test
```bash
node server.js
```

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image06.png)


7.  Install PM2 to manage backend process
```bash
npm install -g pm2
pm2 start server.js
pm2 save
pm2 startup
```

![image.png](/foodapp-high-availability/images/6-Backend/6.2-ConfigurePM2/image07.png)

