# 🚀 Configuring Secure Access to a Windows Server in a Private AWS Subnet

## 📌 Project Overview

This project demonstrates how to securely deploy a **Windows Server instance in a private subnet** within AWS and access it from a local machine using a **Bastion Host (Jump Server)** or **AWS Systems Manager (SSM)**.

---

## 🧱 Architecture

* **VPC** with CIDR block (10.0.0.0/16)
* **Public Subnet** (10.0.1.0/24) → Bastion Host
* **Private Subnet** (10.0.2.0/24) → Windows Server
* **Internet Gateway** → For public access
* **Route Tables** → Control traffic flow
* **Security Groups** → Restrict access

### 🔄 Access Flow

Local Machine → Bastion Host → Private Windows Server

---

## ⚙️ Services Used

* Amazon VPC
* Amazon EC2
* Internet Gateway
* Route Tables
* Security Groups
* AWS Systems Manager (Optional)

---

## 🚀 Step-by-Step Implementation

### 1️⃣ Create VPC

* CIDR: `10.0.0.0/16`

---

### 2️⃣ Create Subnets

* Public Subnet: `10.0.1.0/24`
* Private Subnet: `10.0.2.0/24`

---

### 3️⃣ Configure Internet Gateway

* Create Internet Gateway
* Attach to VPC
* Add route:

  ```
  0.0.0.0/0 → Internet Gateway
  ```

---

### 4️⃣ Configure Route Tables

#### Public Route Table

* Associate with Public Subnet
* Route:

  ```
  0.0.0.0/0 → IGW
  ```

#### Private Route Table

* Associate with Private Subnet
* No internet route

---

### 5️⃣ Launch Bastion Host (Public Instance)

* Subnet: Public
* Enable Public IP
* Security Group:

  * Allow RDP (3389) from your IP

---

### 6️⃣ Launch Windows Server (Private Instance)

* Subnet: Private
* Disable Public IP
* Security Group:

  * Allow RDP only from Bastion subnet (10.0.1.0/24)

---

### 7️⃣ Connect to Instances

#### Option A: Bastion Method

1. Connect to Bastion via RDP / Chrome Remote Desktop
2. From Bastion, connect to Private Windows Server using its Private IP

#### Option B: AWS Systems Manager (Recommended)

1. Attach IAM Role: `AmazonSSMManagedInstanceCore`
2. Use Session Manager to connect without RDP

---

## 🔐 Security Best Practices

* Do NOT expose private instance to internet
* Restrict RDP access to specific IP ranges
* Use IAM roles instead of credentials
* Prefer AWS SSM over Bastion for better security

---

## 🎯 Outcome

* Successfully deployed a secure Windows Server in a private subnet
* Accessed it using controlled and secure methods

---

## YOUTUBE
https://youtu.be/zIgsnJEaXyo
