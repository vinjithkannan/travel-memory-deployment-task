# TravelMemory Application Deployment on AWS

## Project Overview

TravelMemory is a MERN Stack (MongoDB, Express.js, React.js, Node.js) application deployed on Amazon Web Services (AWS). This deployment uses Amazon EC2, Nginx, PM2, Application Load Balancer (ALB), Auto Scaling Group (ASG), MongoDB Atlas, and Cloudflare to provide a scalable and highly available environment.

---

# Deployment Architecture
![App Screenshot](assets/deployment-assignment-arch-diagram.png)
---

# Prerequisites

* AWS Account
* EC2 Key Pair
* MongoDB Atlas Cluster
* Registered Domain Name
* Cloudflare Account / DNS 
* GitHub Repository Access

Repository:
https://github.com/UnpredictablePrashant/TravelMemory

---

# Step 1: Launch EC2 Instance

1. Navigate to AWS Console.
2. Open EC2 Dashboard.
3. Launch a new EC2 instance.

Configuration:

* AMI: Ubuntu Server 22.04 LTS
* Instance Type: t2.micro (Testing)
* Key Pair: Create or Select Existing
* Security Group:

    * SSH (22)
    * HTTP (80)
    * HTTPS (443)

![App Screenshot](assets/deployment-assignment-ec2-instance.png)
---

# Step 2: Connect to EC2
```bash
ssh -i travelmemory.pem ubuntu@<PUBLIC_IP>
```
---
# Step 3: Update Ubuntu Packages

```bash
sudo apt update
sudo apt upgrade -y
```
---
# Step 4: Install Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```
Verify installation:

```bash
node -v
npm -v
```
---
# Step 5: Install Git
```bash
sudo apt install git -y
```
Verify:
```bash
git --version
```
---
# Step 6: Install PM2
PM2 is used to manage Node.js processes.
```bash
sudo npm install -g pm2
```

Verify:
```bash
pm2 -v
```
---
# Step 7: Install Nginx
```bash
sudo apt install nginx -y
```
Verify:
```bash
sudo systemctl status nginx
```
---
# Step 8: Clone TravelMemory Repository
```bash
git clone https://github.com/UnpredictablePrashant/TravelMemory.git
cd TravelMemory
```
---
# Step 9: Configure MongoDB Atlas

1. Create a MongoDB Atlas Cluster.
2. Create a Database User.
3. Whitelist EC2 Public IP.
4. Obtain MongoDB Connection String.

Example:

```text
mongodb+srv://username:password@cluster.mongodb.net/travelmemory
```
![App Screenshot](assets/deployment-assignment-mongo-cluster.png)
---

---
# Step 10: Backend Setup

Navigate to backend:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create `.env` file:

```env
PORT=3000
MONGO_URL=<mongodb_connection_string>
```

---

# Step 11: Start Backend Application

Run:

```bash
pm2 start index.js --name backend
```

Verify:

```bash
pm2 status
```

Save configuration:

```bash
pm2 save
pm2 startup
```
![App Screenshot](assets/deployment-assignment-pm2-status.png)
---

---

# Step 12: Configure Nginx Reverse Proxy

Create configuration:

```bash
sudo nano /etc/nginx/sites-available/backend
```

Configuration:
![App Screenshot](assets/deployment-assignment-nginx-backend.png)
---


Enable:

```bash
sudo ln -s /etc/nginx/sites-available/backend /etc/nginx/sites-enabled/
```

Test:

```bash
sudo nginx -t
```

Restart:

```bash
sudo systemctl restart nginx
```

---

# Step 13: Frontend Setup

Navigate to frontend:

```bash
cd ../frontend
```

Install dependencies:

```bash
npm install
```

---

# Step 14: Update API Endpoint

Open:

```bash
frontend/src/utils/urls.js
```

Update:

```javascript
const BASE_URL = "https://api.example.com";
```

---

# Step 15: Build Frontend

```bash
npm run build
```

---

# Step 16: Deploy React Build

Create deployment directory:

```bash
sudo mkdir -p /var/www/travelmemory
```

Copy build files:

```bash
sudo cp -r build/* /var/www/travelmemory/
```

Create frontend Nginx configuration:

```bash
sudo nano /etc/nginx/sites-available/frontend
```

Configuration:
![App Screenshot](assets/deployment-assignment-nginx-frontend.png)
---


Enable:

```bash
sudo ln -s /etc/nginx/sites-available/frontend /etc/nginx/sites-enabled/
```

Restart Nginx:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

# Step 17: Create AMI

After verifying that both frontend and backend are working:

1. Open EC2 Console.
2. Select configured instance.
3. Actions → Image and Templates → Create Image.

This AMI will be used by Auto Scaling Group.

![App Screenshot](assets/deployment-assignment-ami-template.png)
---

---

# Step 18: Create Launch Template

1. Open EC2 Console.
2. Navigate to Launch Templates.
3. Create Launch Template.
4. Select created AMI.
5. Configure:

    * Instance Type
    * Security Group
    * Key Pair

Save template.

![App Screenshot](assets/deployment-assignment-launch-template.png)
---

# Step 19: Create Auto Scaling Group

1. Open Auto Scaling Groups.
2. Create Auto Scaling Group.
3. Select Launch Template.

Configuration:

* Minimum Capacity: 1
* Desired Capacity: 2
* Maximum Capacity: 4

Attach Application Load Balancer.

Scaling Policy:

* Scale Out: CPU > 70%
* Scale In: CPU < 30%


![App Screenshot](assets/deployment-assignment-auto-scaling-group.png)
---
![App Screenshot](assets/deployment-assignment-target-group.png)
---
![App Screenshot](assets/deployment-assignment-security-groups.png)
---

# Step 20: Create Application Load Balancer

Create Frontend ALB:

* Listener: 80, 443
* Target Group: Frontend Instances

Create Backend ALB:

* Listener: 80, 443
* Target Group: Backend Instances

Verify health checks pass successfully.


![App Screenshot](assets/deployment-assignment-load-balancer.png)
---

# Step 21: Configure Cloudflare DNS

Add domain to Cloudflare.

Update Nameservers at Domain Registrar.

Create DNS records:

![App Screenshot](assets/deployment-assignment-dns-setup.png)
---

# Validation

Frontend:

```text
https://travel.apoyosoft.com
```

Backend:

```text
https://api.apoyosoft.com
```

Health Checks:

```bash
curl https://api.apoyosoft.com
```

Verify:

* Backend responds successfully
* Frontend loads correctly
* ALB target groups are healthy
* Auto Scaling Group launches instances automatically
* Cloudflare DNS resolves successfully

![App Screenshot](assets/deployment-assignment-application-screen-1.png)
---
![App Screenshot](assets/deployment-assignment-application-screen-2.png)
---

# Screenshots Included

* EC2 Instance
* Security Group
* MongoDB Atlas Cluster
* PM2 Status
* Nginx Configuration
* Backend API Response
* Frontend Deployment
* Launch Template
* Auto Scaling Group
* Target Groups
* Application Load Balancer
* Cloudflare DNS Configuration
* Final Application Landing Page

---

# Conclusion

The TravelMemory MERN application has been successfully deployed on AWS using EC2, Nginx, PM2, Application Load Balancer, Auto Scaling Group, MongoDB Atlas, and Cloudflare. The architecture supports scalability, high availability, and secure access through custom domain integration.
