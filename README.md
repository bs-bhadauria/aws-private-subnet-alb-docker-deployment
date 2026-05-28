# Secure Multi-Tier AWS DevOps Deployment using Docker, Bastion Host & Application Load Balancer

## Project Overview

This project demonstrates a real-world secure cloud architecture implementation on AWS by integrating core AWS networking concepts with DevOps practices such as Dockerized deployment, secure remote access, Auto Scaling, and Load Balancing.

The primary objective of this project was to securely deploy applications inside private subnets without directly exposing backend EC2 instances to the internet.

The infrastructure was designed using a custom VPC with public and private subnets across multiple Availability Zones for high availability and security.

---

# Architecture Used

```text
                    Internet Users
                           │
                           ▼
              ┌────────────────────────┐
              │ Application Load       │
              │ Balancer (ALB)         │
              └────────────────────────┘
                           │
          ┌────────────────┴────────────────┐
          │                                 │
          ▼                                 ▼
 ┌─────────────────┐               ┌─────────────────┐
 │ Private EC2-1   │               │ Private EC2-2   │
 │ Python HTTP App │               │ Dockerized App  │
 └─────────────────┘               └─────────────────┘
          ▲                                 ▲
          │                                 │
          └──────────────┬──────────────────┘
                         │
                         ▼
              ┌────────────────────┐
              │ Bastion Host /     │
              │ Jump Server        │
              └────────────────────┘
                         │
                         ▼
                    Developer
```

---

# Key Features

- Custom AWS VPC creation
- Multi-AZ architecture
- Public and Private Subnets
- Secure Bastion Host setup
- EC2 instances inside private subnet
- Auto Scaling Group configuration
- Launch Template usage
- Dockerized application deployment
- Docker Hub image pulling
- Application Load Balancer integration
- Target Group configuration
- NAT Gateway implementation
- Security Group based protection
- Real-world cloud security practices
- High availability architecture

---

# AWS Services Used

| Service | Purpose |
|---|---|
| VPC | Network isolation |
| Public Subnet | Bastion Host deployment |
| Private Subnet | Secure application hosting |
| EC2 | Application servers |
| Auto Scaling Group | Automatic scaling & management |
| Launch Template | EC2 launch configuration |
| Bastion Host | Secure SSH access |
| Application Load Balancer | Traffic distribution |
| Target Group | Routing requests to EC2 |
| NAT Gateway | Outbound internet for private EC2 |
| Security Groups | Network-level firewall |
| IAM | Secure access management |

---

# 🐳 DevOps Integration

This project also integrates DevOps practices using Docker.

A custom Docker image of my project website was pushed to Docker Hub and later pulled inside a private EC2 instance.

## Docker Workflow Used

### Pull Docker Image

```bash
docker pull bsbhadauria/kamera-website:latest
```

### Run Docker Container

```bash
docker run -d -p 8000:80 --name kamera-app bsbhadauria/kamera-website:latest
```

---

# Secure Access Flow

Since private EC2 instances do not have public IP addresses, they cannot be accessed directly from the internet.

To solve this securely:

1. Created a Bastion Host inside the public subnet
2. Connected to Bastion Host using SSH
3. Copied the private EC2 `.pem` key securely into Bastion Host
4. Accessed private EC2 instances through Bastion Host

---

# Load Balancer Configuration

An Application Load Balancer (ALB) was configured to distribute traffic across private EC2 instances securely.

## ALB Configuration

| Configuration | Value |
|---|---|
| Type | Internet-facing |
| Listener | HTTP : 80 |
| Target Group | Private EC2 Instances |
| Routing | Port 8000 |
| Health Check Path | `/` |

---

# Application Access

The application was successfully accessible publicly using the ALB DNS endpoint:

```text
http://aws-project-prod-lb-422594618.ap-south-1.elb.amazonaws.com
```

---

# Challenges Faced

## 1️⃣ Docker Port Mapping Issue

### Problem

Initially, the Docker container was running on port `80` while the ALB Target Group was forwarding traffic to port `8000`.

This caused:

- Unhealthy Target Group
- Failed health checks
- Application inaccessible

### Solution

Stopped the container and relaunched it using correct port mapping:

```bash
docker run -d -p 8000:80 --name kamera-app bsbhadauria/kamera-website:latest
```

After correcting the port configuration, the ALB successfully routed traffic.

---

## 2️⃣ HTTPS Redirection Issue on Mobile Devices

### Problem

The application worked correctly on laptops but failed on mobile devices.

After investigation, it was discovered that mobile browsers automatically forced HTTPS requests, while the ALB was configured only for HTTP.

### Solution

Explicitly using:

```text
http://aws-project-prod-lb-422594618.ap-south-1.elb.amazonaws.com
```

resolved the issue across all devices.

---

# Security Implementations

- Private subnet based application hosting
- No direct public exposure of backend EC2 instances
- Bastion Host based controlled SSH access
- Security Group level filtering
- NAT Gateway for secure outbound internet access
- Load Balancer acting as secure public entry point

---

# Key Learnings

Through this project, I gained practical hands-on experience in:

- AWS Cloud Networking
- Secure Infrastructure Design
- VPC & Subnet Architecture
- Bastion Host Implementation
- Dockerized Deployments
- Application Load Balancer Configuration
- Auto Scaling Concepts
- Security Group Management
- DevOps & Cloud Integration
- Real-world troubleshooting

---

# Future Improvements

- HTTPS setup using ACM Certificate
- Route53 custom domain integration
- CI/CD pipeline implementation
- Docker Compose / Kubernetes migration
- Monitoring using CloudWatch
- Infrastructure as Code using Terraform

---

# Technologies Used

- AWS
- EC2
- VPC
- Auto Scaling Group
- Application Load Balancer
- Docker
- Docker Hub
- Linux (Ubuntu)
- Git Bash
- SSH
- HTML/CSS
- Python HTTP Server

---

# Author

## Bhoopendra Singh Bhadauria

- DevOps Enthusiast
- AWS Cloud Learner
- Docker & Linux Practitioner

---

# Project Status

✅ Completed Successfully  
✅ Publicly Accessible  
✅ Dockerized Deployment Working  
✅ ALB Routing Working  
✅ Secure Private Architecture Implemented  

---
