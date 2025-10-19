# AWS EC2 Web Server Project

This project demonstrates a simple two-tier AWS architecture using EC2. A basic web server was launched on EC2 using Amazon Linux 2, with Apache installed to serve a custom web page.

## ✅ Architecture Overview

User
↓
EC2 Instance (Web Server)


## ✅ Services Used
- **EC2** – Web server hosting
- **Apache (httpd)** – Web server software
- **IAM** – Secure AWS access
- **Security Groups** – Network and port control

## ✅ Key Features
- Fully serverless web server deployment
- Custom HTML web page hosted on EC2
- Publicly accessible via a static IP
- Hands-on experience with AWS architecture, security groups, and instance management

## ✅ Steps to Recreate
1. Launch an EC2 instance (Amazon Linux 2, t2.micro)
2. Configure security group for SSH (22) and HTTP (80)
3. Connect via SSH
4. Install Apache: `sudo yum install -y httpd`
5. Start Apache and enable on reboot
6. Replace default page with custom HTML (`index.html`)

## ✅ Live Demo
The web server is live at:

http://3.10.119.173/


## ✅ Author
**Ayub Bashir** – AWS Certified Solutions Architect
