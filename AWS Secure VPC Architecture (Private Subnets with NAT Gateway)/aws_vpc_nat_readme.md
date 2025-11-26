# AWS VPC with Public & Private Subnets and NAT Gateway

## 📘 Overview
This project demonstrates the creation of a **secure AWS VPC architecture** with **public and private subnets**, an **Internet Gateway**, and a **NAT Gateway** to enable controlled outbound internet access from private subnets. This is a real hands-on implementation following AWS best practices.

The goal of this project is to understand foundational AWS networking concepts and build production-style cloud infrastructure.

---

## 🎯 Objectives
- Create a **VPC** (10.0.0.0/16)
- Deploy **public subnets** and **private subnets** across availability zones
- Attach an **Internet Gateway (IGW)** to the VPC
- Create a **NAT Gateway** in a public subnet
- Configure **route tables** for proper routing:
  - Public → Internet Gateway
  - Private → NAT Gateway
- Launch EC2 instances for network testing
- Verify internet connectivity from a **private subnet** using NAT

---

## 🏗 Architecture Diagram
_Add your architecture image here: `architecture-diagram.png`_

**Architecture Components:**
- VPC (10.0.0.0/16)
- 2 Public Subnets
- 2 Private Subnets
- Internet Gateway
- NAT Gateway (in a public subnet)
- Public Route Table
- Private Route Table
- EC2 instance in private subnet

---

## 🛠 AWS Services Used
- **VPC**
- **Subnets (Public & Private)**
- **Internet Gateway**
- **NAT Gateway**
- **Route Tables**
- **Elastic IP**
- **EC2 Instances**
- **Security Groups**


## 🧪 Testing
- **Private instance cannot receive inbound traffic from internet** ✔
- **Private instance can access the internet via NAT Gateway** ✔
- **Public instance has direct internet access through IGW** ✔




## 📬 Contact
Feel free to reach out if you'd like feedback or help on AWS/DevOps learning.

