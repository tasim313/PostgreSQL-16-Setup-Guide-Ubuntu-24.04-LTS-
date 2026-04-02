# 🚀 PostgreSQL 16 Setup Guide (Ubuntu 24.04 LTS)

This repository provides a **production-ready, step-by-step guide** to install, configure, and run PostgreSQL 16 on Ubuntu 24.04 (Noble).

It follows **industry best practices** to ensure stability, security, and scalability.

---

## 📌 Table of Contents

- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Service Management](#-service-management)
- [Database & User Setup](#-database--user-setup)
- [Remote Access Configuration](#-remote-access-configuration)
- [Firewall Setup](#-firewall-setup)
- [Connection Testing](#-connection-testing)
- [Security Hardening](#-security-hardening)
- [Performance Tuning](#-performance-tuning)
- [Troubleshooting](#-troubleshooting)

---

## 🧱 Prerequisites

- Ubuntu 24.04 LTS (Noble)
- Sudo privileges
- Internet connectivity

---

## ⚙️ Installation

### Step 1: Update System

```bash
sudo apt update && sudo apt upgrade -y
```
###  Step 2: Install Dependencies

```bash
sudo apt install -y curl ca-certificates
```

###  Step 3: Install PostgreSQL 16
```bash
sudo apt install -y postgresql postgresql-client libpq-dev
```
### 🔄 Service Management

# Check PostgreSQL status:

```bash
sudo systemctl status postgresql
```
# Start service (if not running):
```bash
sudo systemctl start postgresql
```
# Enable auto-start:
```bash
sudo systemctl enable postgresql
```

# 🗄️ Database & User Setup
Switch to PostgreSQL system user:
```bash
sudo -i -u postgres
```
# Access PostgreSQL shell:
```bash
psql
```

# Create database and user:
```bash
CREATE DATABASE mydb;

CREATE USER myuser WITH PASSWORD 'StrongPassword123';

ALTER ROLE myuser SET client_encoding TO 'utf8';
ALTER ROLE myuser SET default_transaction_isolation TO 'read committed';
ALTER ROLE myuser SET timezone TO 'UTC';

GRANT ALL PRIVILEGES ON DATABASE mydb TO myuser;
```
# Exit:
```bash
\q
```

### 🌐 Remote Access Configuration

## Step 1: Edit PostgreSQL Config
```bash
sudo nano /etc/postgresql/16/main/postgresql.conf
```
# Update:
```bash
listen_addresses = '*'
```
## Step 2: Configure Client Authentication
```bash
sudo nano /etc/postgresql/16/main/pg_hba.conf
```
# Add:
```bash
host    all             all             0.0.0.0/0               md5
```
⚠️ For production, restrict IP range instead of 0.0.0.0/0.

### Step 3: Restart PostgreSQL
```bash
sudo systemctl restart postgresql
```
🔥 Firewall Setup

Allow PostgreSQL port:
```bash
sudo ufw allow 5432/tcp
```
🔌 Connection Testing
Local Connection
```bash
psql -U myuser -d mydb -h localhost -W
```
Remote Connection
```bash
psql -U myuser -d mydb -h YOUR_SERVER_IP -W
```
🔐 Security Hardening

Set password for default postgres user:
```bash
sudo -u postgres psql
```
```bash
ALTER USER postgres PASSWORD 'VeryStrongPassword';
```
⚡ Performance Tuning

Edit configuration:
```bash
sudo nano /etc/postgresql/16/main/postgresql.conf
```
Recommended baseline:
```bash
shared_buffers = 1GB
work_mem = 16MB
effective_cache_size = 3GB
```
Adjust based on server RAM.

### 🛠️ Troubleshooting
Check Service Logs
```bash
sudo journalctl -u postgresql
```
Verify Port
```bash
sudo netstat -plnt | grep 5432
```
Test Connection
```bash
psql -U myuser -d mydb -h localhost -W
```
⚠️ Common Pitfalls
- PostgreSQL service not restarted after config changes
- Incorrect pg_hba.conf configuration
- Firewall blocking port 5432
- Weak passwords
- Using root instead of postgres user