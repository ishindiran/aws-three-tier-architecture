# AWS 3-Tier Web Application Architecture (Nginx, Flask & Amazon RDS MySQL)

**Author:** Ishindiran Saravanan  
**AWS Region:** `ap-southeast-2` (Asia Pacific – Sydney)  
**Source Application Repository:** [Three-Tier-Architecture](https://github.com/Vennilavanguvi/Three-Tier-Architecture.git)  
**Date:** December 2026  

---

## Overview

This project implements a secure, fault-tolerant, and scalable **3-Tier Web Application Architecture** inside a custom Amazon VPC spanning two Availability Zones. The stack separates the **Presentation (Web) Tier**, **Application (API) Tier**, and **Database Tier** into isolated public and private subnets, enforces least-privilege security group chaining, uses dual Application Load Balancers (Internet-facing and Internal), and achieves automated self-healing through EC2 Auto Scaling Groups built from Golden AMIs.

---

## Architecture Diagram

```text
                                 Internet
                                    │
                                    ▼
                        ┌───────────────────────┐
                        │   Internet Gateway    │
                        │    three-tier-igw     │
                        └───────────┬───────────┘
                                    │
                                    ▼
                        ┌───────────────────────┐
                        │   Public ALB (HTTP)   │  SG: public-alb-sg (80 from 0.0.0.0/0)
                        │    public-web-alb     │
                        └───────────┬───────────┘
                                    │ Forward (web-tg :80)
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
     ┌──────────────────────────┐    ┌──────────────────────────┐
     │  Public Web Subnet 1     │    │  Public Web Subnet 2     │
     │  10.0.1.0/24 (AZ 1)      │    │  10.0.2.0/24 (AZ 2)      │
     │  Nginx Reverse Proxy     │    │  Nginx Reverse Proxy     │
     │  (web-tier-asg)          │    │  (web-tier-asg)          │
     │  + NAT GW (three-tier-nat)│   │                          │
     └──────────────┬───────────┘    └──────────────┬───────────┘
                    │        SG: web-tier-sg        │
                    └───────────────┬───────────────┘
                                    │ /api/ -> Proxy Pass (HTTP :80)
                                    ▼
                        ┌───────────────────────┐
                        │  Internal ALB (HTTP)  │  SG: internal-alb-sg (80 from web-tier-sg)
                        │   app-internal-alb    │
                        └───────────┬───────────┘
                                    │ Forward (app-tg :5000)
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
     ┌──────────────────────────┐    ┌──────────────────────────┐
     │  Private App Subnet 1    │    │  Private App Subnet 2    │
     │  10.0.3.0/24 (AZ 1)      │    │  10.0.4.0/24 (AZ 2)      │
     │  Python 3 / Flask (:5000)│    │  Python 3 / Flask (:5000)│
     │  (app-tier-asg, systemd) │    │  (app-tier-asg, systemd) │
     └──────────────┬───────────┘    └──────────────┬───────────┘
                    │        SG: app-tier-sg        │
                    └───────────────┬───────────────┘
                                    │ MySQL (TCP :3306)
                                    ▼
     ┌──────────────────────────────────────────────────────────┐
     │  Private DB Subnets: 10.0.5.0/24 (AZ 1) & 10.0.6.0/24    │
     │  Amazon RDS MySQL (three-tier-mysql-db-new)              │
     │  Database: feedbackdb | Table: feedback                  │
     │  Publicly Accessible: No | SG: db-tier-sg                │
     └──────────────────────────────────────────────────────────┘
```

---

## Technology Stack & AWS Services

* **Networking:** Amazon VPC (`three-tier-vpc`), Subnets (2 Public, 4 Private across 2 AZs), Internet Gateway, NAT Gateway with Elastic IP, Custom Route Tables
* **Compute & OS:** Amazon EC2 (`t3.micro`, Ubuntu Server 24.04 LTS), AWS Systems Manager Session Manager (`three-tier-ec2-ssm-role`)
* **Load Balancing & Scaling:** Application Load Balancers (Internet-facing & Internal), Target Groups, Golden AMIs, Launch Templates, EC2 Auto Scaling Groups
* **Web Server & Reverse Proxy:** Nginx (`/etc/nginx/nginx.conf`)
* **Backend Application:** Python 3, Flask, PyMySQL, Virtual Environment (`venv`), `systemd` service (`flask-app.service`)
* **Database:** Amazon RDS for MySQL (`db.t3.micro` / `db.t4g.micro`, Single-AZ, Private Subnet Group)

---

## Infrastructure Specifications

### 1. VPC & Subnet Layout (`three-tier-vpc` — `10.0.0.0/16`)

DNS resolution and DNS hostnames are enabled across the VPC.

| Subnet Name | CIDR Block | Tier | Route Table | Outbound Route |
| :--- | :--- | :--- | :--- | :--- |
| `public-web-subnet-1` | `10.0.1.0/24` | Web (Public, AZ 1) | `public-rt` | `0.0.0.0/0` → `three-tier-igw` |
| `public-web-subnet-2` | `10.0.2.0/24` | Web (Public, AZ 2) | `public-rt` | `0.0.0.0/0` → `three-tier-igw` |
| `private-app-subnet-1` | `10.0.3.0/24` | App (Private, AZ 1) | `private-app-rt` | `0.0.0.0/0` → `three-tier-nat` |
| `private-app-subnet-2` | `10.0.4.0/24` | App (Private, AZ 2) | `private-app-rt` | `0.0.0.0/0` → `three-tier-nat` |
| `private-db-subnet-1` | `10.0.5.0/24` | DB (Private, AZ 1) | `private-db-rt` | `10.0.0.0/16` (Local only) |
| `private-db-subnet-2` | `10.0.6.0/24` | DB (Private, AZ 2) | `private-db-rt` | `10.0.0.0/16` (Local only) |

* **NAT Gateway:** `three-tier-nat` deployed in `public-web-subnet-1` with an Elastic IP so private App instances can pull OS packages, Python dependencies, and SSM endpoints without exposing public IPv4 addresses.

### 2. Least-Privilege Security Group Chaining

Traffic is strictly restricted by referencing upstream Security Group IDs rather than broad CIDR ranges:

| Security Group | Attached To | Inbound Protocol & Port | Allowed Source |
| :--- | :--- | :--- | :--- |
| `public-alb-sg` | `public-web-alb` | HTTP (`80`) | `0.0.0.0/0` |
| `web-tier-sg` | Web EC2s / `web-tier-asg` | HTTP (`80`) | `public-alb-sg` |
| `internal-alb-sg` | `app-internal-alb` | HTTP (`80`) | `web-tier-sg` |
| `app-tier-sg` | App EC2s / `app-tier-asg` | Custom TCP (`5000`) | `internal-alb-sg` |
| `db-tier-sg` | `three-tier-mysql-db-new` | MySQL/Aurora (`3306`) | `app-tier-sg` |

*Note: Temporary `My IP` HTTP (`80`) access used during initial Web Tier validation was removed from `web-tier-sg` once `public-web-alb` became active.*

### 3. Load Balancers & Target Groups

| Load Balancer | Scheme | Subnets | Security Group | Listener | Target Group | Health Check |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `public-web-alb` | Internet-facing | `public-web-subnet-1`, `public-web-subnet-2` | `public-alb-sg` | `HTTP:80` | `web-tg` (`HTTP:80`) | `GET /` (HTTP 200) |
| `app-internal-alb` | Internal | `private-app-subnet-1`, `private-app-subnet-2` | `internal-alb-sg` | `HTTP:80` | `app-tg` (`HTTP:5000`) | `GET /` (HTTP 200) |

### 4. Database Tier (Amazon RDS MySQL)

* **DB Instance Identifier:** `three-tier-mysql-db-new`
* **DB Subnet Group:** `three-tier-db-subnet-group` (`10.0.5.0/24`, `10.0.6.0/24`)
* **Publicly Accessible:** `No`
* **Security Group:** `db-tier-sg`
* **Database & Table:** `feedbackdb.feedback`

### 5. High Availability & Auto Scaling (Bonus Task)

| Component | Web Tier | Application Tier |
| :--- | :--- | :--- |
| **Golden AMI** | `web-tier-ami` (Nginx auto-enabled) | `app-tier-ami` (`flask-app.service` auto-enabled) |
| **Launch Template** | `web-tier-lt` (`t3.micro`, `web-tier-sg`) | `app-tier-lt` (`t3.micro`, `app-tier-sg`, `three-tier-ec2-ssm-role`) |
| **Auto Scaling Group** | `web-tier-asg` | `app-tier-asg` |
| **Capacity (Min / Desired / Max)** | `2` / `2` / `4` | `2` / `2` / `4` |
| **Health Checks** | EC2 + ELB (`web-tg`, 180s grace) | EC2 + ELB (`app-tg`, 180s grace) |
| **Scaling Policy** | Target Tracking — Average CPU `60%` | Target Tracking — Average CPU `60%` |

---

## Core Configurations

### Nginx Reverse Proxy (`/etc/nginx/nginx.conf`)

Configured on the Web Tier instances to serve the static frontend from `/var/www/html` and forward `/api/` calls to the Internal Application Load Balancer (stripping the `/api/` prefix via the trailing slash in `proxy_pass`):

```nginx
server {
    listen 80;
    server_name _;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://internal-app-internal-alb-289619458.ap-southeast-2.elb.amazonaws.com/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Flask `systemd` Service (`/etc/systemd/system/flask-app.service`)

Configured on the App Tier prior to Golden AMI capture so newly launched Auto Scaling instances automatically boot with Flask listening on port `5000`:

```ini
[Unit]
Description=Three-Tier Flask Backend API
After=network-online.target
Wants=network-online.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/Three-Tier-Architecture
ExecStart=/home/ubuntu/Three-Tier-Architecture/venv/bin/python /home/ubuntu/Three-Tier-Architecture/app.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### MySQL Schema (`feedbackdb`)

Executed from `app-ec2-1` against `three-tier-mysql-db-new`:

```sql
CREATE DATABASE feedbackdb;
USE feedbackdb;

CREATE TABLE feedback (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    feedback TEXT,
    created TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## End-to-End Verification & Testing

1. **App Tier Local Health Check (Private App EC2):**
   ```bash
   curl -i http://localhost:5000
   # HTTP/1.1 200 OK -> {"status":"Flask is running"}
   ```
2. **Web-to-App Internal ALB Verification (Public Web EC2):**
   ```bash
   curl -i --max-time 5 http://internal-app-internal-alb-289619458.ap-southeast-2.elb.amazonaws.com/
   # HTTP/1.1 200 OK -> {"status":"Flask is running"}
   ```
3. **Nginx Reverse Proxy Check (Public Web EC2):**
   ```bash
   sudo nginx -t
   curl -i http://localhost/api/
   # HTTP/1.1 200 OK -> {"status":"Flask is running"}
   ```
4. **Browser Submission & RDS Persistence Check:**
   * Opened `http://<public-web-alb-dns>` in a browser and submitted customer feedback via the web form.
   * Verified the persisted record directly inside Amazon RDS from the private App Tier:
   ```bash
   mysql -h three-tier-mysql-db-new.chqoikoe0xk3.ap-southeast-2.rds.amazonaws.com -P 3306 -u admin -p -e "USE feedbackdb; SELECT * FROM feedback;"
   ```
5. **Auto Scaling Self-Healing Validation:**
   * Retired original standalone instances (`web-ec2-1`, `web-ec2-2`, `app-ec2-1`, `app-ec2-2`) after ASG targets registered as **Healthy**.
   * Confirmed `web-tier-asg` and `app-tier-asg` maintained `Desired: 2` across both Availability Zones automatically when an instance was terminated.

---

## Key Troubleshooting Lessons Learned

* **RDS Authentication (`ERROR 1045`):** Confirmed VPC/SG connectivity worked when MySQL rejected credentials; resolved by resetting the RDS master password under **Self managed** credentials with **Apply immediately** enabled.
* **Flask Startup & Repo Config Fixes:** Corrected `DB.md`'s unquoted `DB_CONFIG` keys and target path (`~/Three-Tier-Architecture/app.py` instead of `~/app.py`), activated the Python `venv`, and migrated Flask from `nohup` to `systemd` before creating `app-tier-ami`.
* **Security Group Isolation Proof:** Attempting to curl `app-internal-alb` from `app-ec2-1` (`10.0.3.86`) timed out as designed because `internal-alb-sg` permits port `80` exclusively from `web-tier-sg`.
* **Nginx Ubuntu User & Default Site Override:** Kept `user www-data;` in `/etc/nginx/nginx.conf` and commented out `include /etc/nginx/sites-enabled/*;` so Ubuntu's default site did not intercept port `80`.
* **Auto Scaling Capacity Bounds:** Updated **Max desired capacity** from the default `1` to `4` alongside **Min/Desired `2`** to satisfy AWS capacity constraints.

---

## Project Screenshots

Save the captured evidence in a `screenshots/` directory using the naming convention below so all previews render automatically in GitHub:

| Task | Description | File Path |
| :--- | :--- | :--- |
| **Task 1** | VPC Resource Map (`three-tier-vpc`), 6 Subnets, IGW/NAT, 3 Route Tables | `screenshots/Task01_VPC_ResourceMap.png` |
| **Tasks 2–3** | EC2 Instances (Public Web & Private App), Nginx & Flask `systemd` Status | `screenshots/Task02_03_EC2_Instances.png` |
| **Task 4** | Amazon RDS Connectivity (`Publicly accessible: No`) & MySQL Schema | `screenshots/Task04_RDS_Details.png` |
| **Task 5** | Inbound Rules for all 5 Chained Security Groups | `screenshots/Task05_SecurityGroups.png` |
| **Tasks 6–7** | Public ALB (`web-tg` Healthy) & Internal ALB (`app-tg` Healthy) | `screenshots/Task06_07_ALBs_TargetGroups.png` |
| **Task 8** | Nginx `/api/` Reverse Proxy Config & `curl http://localhost/api/` Proof | `screenshots/Task08_Nginx_Proxy.png` |
| **Tasks 9–10** | Live Public ALB Form Submission & RDS `SELECT * FROM feedback;` Output | `screenshots/Task10_E2E_RDS_Proof.png` |
| **Bonus** | Golden AMIs, Launch Templates, and Auto Scaling Groups (`2 / 2 / 4`) | `screenshots/Bonus_ASG_Overview.png` |

---

## Resource Teardown (Cost Control)

To return AWS billing in `ap-southeast-2` to **$0.00** after capturing screenshots, billable resources were deleted in dependency order:

1. Deleted **`web-tier-asg`** and **`app-tier-asg`** first (preventing automatic instance relaunches).
2. Verified all EC2 instances transitioned to **Terminated**.
3. Deleted **`public-web-alb`** and **`app-internal-alb`**.
4. Deleted **`three-tier-mysql-db-new`** with final snapshots and automated backup retention unchecked.
5. Deleted **`three-tier-nat`** and released its associated **Elastic IP** once NAT deletion completed.
6. Deregistered **`web-tier-ami`** and **`app-tier-ami`** and deleted their backing **EBS Snapshots**.