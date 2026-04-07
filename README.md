# 🚀 EC2 Deployment with Elastic IP (AWS)

## 📌 Overview

This project demonstrates how to deploy an application on an AWS EC2 instance and expose it using a static public IP via Elastic IP.

It ensures:

* Stable public access
* No IP change on restart
* Simple production deployment setup

---

## 🏗️ Architecture

```
Internet
   ↓
Elastic IP (Static Public IP)
   ↓
EC2 Instance (Application Server)
```

---

## ⚙️ Prerequisites

* AWS Account
* Basic knowledge of Linux commands
* SSH client (Terminal / Git Bash)

---

## 🚀 Setup Guide

### 1. Launch EC2 Instance

* Go to AWS Console → EC2
* Launch Instance:

  * AMI: Ubuntu / Amazon Linux
  * Instance Type: t2.micro (Free tier)
* Configure Security Group:

  * Allow SSH (22)
  * Allow HTTP (80)
  * Allow HTTPS (443)

---

### 2. Allocate Elastic IP

* Navigate to EC2 → Elastic IPs
* Click **Allocate Elastic IP**
* Keep default settings

---

### 3. Associate Elastic IP

* Select the allocated IP
* Click **Associate Elastic IP**
* Choose your EC2 instance

---

### 4. Connect to EC2

```bash
ssh -i your-key.pem ubuntu@<your-elastic-ip>
```

For Amazon Linux:

```bash
ssh -i your-key.pem ec2-user@<your-elastic-ip>
```

---

### 5. Install Web Server

#### Ubuntu:

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl start apache2
```

#### Amazon Linux:

```bash
sudo yum install httpd -y
sudo systemctl start httpd
```

---

### 6. Verify Deployment

Open browser:

```
http://<your-elastic-ip>
```

Expected output:

* Default Apache/Nginx page OR your app

---

## 🔧 Deploy Custom Application

### Example: Node.js App

```bash
# Install Node
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs -y

# Run app
node index.js
```

Access:

```
http://<elastic-ip>:3000
```

---

## 🔐 Security Best Practices

* Restrict SSH access (avoid 0.0.0.0/0)
* Use HTTPS (SSL via Nginx + Certbot)
* Do not expose sensitive ports publicly

---

## 💸 Cost Considerations

* Elastic IP is FREE only when attached to a running EC2
* Charges apply if:

  * IP is unused
  * Instance is stopped

---

## ⚠️ Common Issues

| Issue            | Cause              | Fix                               |
| ---------------- | ------------------ | --------------------------------- |
| Site not loading | Port closed        | Open port 80                      |
| SSH failed       | Wrong key/user     | Verify `.pem` & username          |
| App not visible  | Wrong port         | Use correct port or reverse proxy |
| Timeout error    | Server not running | Start service                     |

---

## 📈 Recommended Improvements

* Use Nginx as reverse proxy
* Add domain via Route53
* Use Load Balancer for scalability
* Setup CI/CD (GitHub Actions)

---

## 📚 References

* AWS EC2 Docs
* AWS Elastic IP Docs

---

## 🧾 License

This project is for educational and deployment reference purposes.
