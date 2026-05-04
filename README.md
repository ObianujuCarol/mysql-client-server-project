# MySQL Client–Server Architecture Project

## 📌 Overview

This project demonstrates the design and implementation of a **client–server architecture** using two Linux-based virtual machines on a cloud environment. The objective was to configure secure remote communication between a MySQL client and a MySQL database server within a private network.

**VPC (Virtual Private Cloud)** is a logically isolated section of a cloud provider’s network where resources such as EC2 instances can be launched in a secure and controlled environment.

---

## 🏗️ Architecture Design

The architecture consists of two EC2 instances deployed within the same VPC:

### 🔹 Server A: MySQL Server

* **Role:** Database host
* **OS:** Ubuntu Server
* **Service:** MySQL Server
* **Function:** Stores and manages database resources

### 🔹 Server B: MySQL Client

* **Role:** Remote access node
* **OS:** Ubuntu Server
* **Service:** MySQL Client
* **Function:** Connects to the database server for queries and operations

---

## ⚙️ Infrastructure Setup

* Provisioned two EC2 instances:

  * `mysql-server`
  * `mysql-client`
* Ensured both instances reside within the same **VPC** for internal communication
* Configured Security Group rules:

  * **Port 22 (SSH):** Remote server access
  * **Port 3306 (MySQL):** Database connectivity (restricted to VPC)

---

## 🛠️ MySQL Server Installation (Server A)

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install mysql-server -y
```

Verify installation:

```bash
sudo systemctl status mysql
```

---

## 🔐 MySQL Security Configuration

Executed:

```bash
sudo mysql_secure_installation
```

Security measures implemented:

* Root password configured
* Anonymous users removed
* Remote root login disabled
* Test database removed

---

## 🌐 Enabling Remote Database Access

Edited MySQL configuration file:

```bash
sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf
```

Updated bind address:

```ini
bind-address = 0.0.0.0
```

Restarted MySQL service:

```bash
sudo systemctl restart mysql
```
Opened mysql

```bash
sudo mysql
```
---

## 👤 User Creation and Privilege Management

Created a dedicated remote user with restricted network access:

```sql
CREATE USER 'Ujay'@'172.31.%' IDENTIFIED BY 'StrongPassword';
GRANT ALL PRIVILEGES ON SUNDAY.* TO 'Ujay'@'172.31.%';
FLUSH PRIVILEGES;
```

---

## 🔥 Network and Security Configuration

* Opened port **3306** for MySQL communication
* Restricted access to **internal VPC range (172.31.0.0/16)**
* Avoided public exposure of the database service

---

## 💻 MySQL Client Setup (Server B)

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install mysql-client -y
```

---

## 🔗 Remote Connection to Database Server

```bash
mysql -p  -u Ujay -h 172.31.xx.xxx 
```

---

## ✅ Verification

Executed:

```sql
SHOW DATABASES;
```

Successful output confirms:

* Network connectivity
* Authentication success
* Proper privilege configuration

### 📸 Screenshot of Successful Connection

### 📸 EC2 Instances Setup

![EC2 Instances](./screenshots/EC2-instances.png)

### 📸 Security Group Configuration

![Security Group](./screenshots/Security-group-rules.png)

### 📸 Successful MySQL Connection

![Database Output](./screenshots/Database.png)

---
## These are some of the challenges i encountered while deploying this project. I also listed the resolutions below:
## ⚠️ Challenges and Resolutions

### 🔸 SSH Connectivity Issues

* Cause: Incorrect security group configuration
* Solution: Enabled inbound rule for port 22

### 🔸 MySQL Remote Access Restriction

* Cause: Default bind address (`127.0.0.1`)
* Solution: Updated to `0.0.0.0`

### 🔸 MySQL Permission Error

```
ERROR 1410 (42000): You are not allowed to create a user with GRANT
```

* Cause: Attempt to grant privileges before creating user
* Solution: Created user first, then applied privileges

### 🔸 Incorrect Network Range

* Issue: Used `172.32.%`
* Fix: Corrected to `172.31.%` (AWS VPC range)

---

## 🔐 Security Best Practices Applied

* Restricted database access to private network only
* Avoided wildcard (`'%'`) where unnecessary
* Disabled remote root access
* Implemented principle of least privilege
* Used strong authentication credentials

---

## 🚀 Conclusion

This project successfully demonstrates how to deploy and configure a secure MySQL client–server architecture in a cloud environment. It highlights key concepts in networking, database security, and system administration.

---

