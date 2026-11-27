# CSCI 4331: Enterprise Network Architecture (Group Project 2)

An enterprise network simulation environment featuring a Private Cloud, Firewall, Data Centre (Web and Database servers), DHCP Server, and Email Server. This project focuses on end-to-end network deployment, service configuration, security policies, and network integration testing using VirtualBox and VMware Workstation environments.

---

## 👥 Prepared By (TEAM IG - Section 02)

| No | Name | Matric Number |
|:---|:---|:---|
| 1 | JAMIL MD ASIF | 2325243 |
| 2 | AHMAD FAHEEM BIN SHARIFUDIN | 2311771 |
| 3 | REZA MD MOUINUR | 2329207 |
| 4 | KALIM ULLAH | 2319293 |
| 5 | DANISH MIFZAL BIN MAHAZIR | 2310327 |
| 6 | MUHAMAD ADAM MIKAIL BIN MUHAMAD ZAWAWI | 2329275 |
| 7 | MUHAMMAD HADI HUSAINI BIN JUMMADI | 2316199 |

**Lecturer's Name:** DR. ZAINAB SENAN MAHMOD ATTAR BASHI  
**Institution:** International Islamic University Malaysia (IIUM)

---

## 🎯 Project Objectives

1. **Design and Build:** Set up a secure, functional simulated enterprise network environment.
2. **Private Cloud Deployment:** Configure an OpenStack DevStack cloud platform for authorized tenants.
3. **Traffic Control:** Establish a firewall between the private cloud and internal network resources.
4. **Data Centre Services:** Deploy an Apache Web Server connected to a secure MySQL Database Server.
5. **Automation:** Implement a DHCP server to auto-allocate IP addresses to user workstations.
6. **Communication:** Deploy a secure, internal Postfix/Dovecot-based email server.
7. **Verification:** Validate and document the routing, security rules, and user connectivity.

---

## 🌐 Network IP Addressing Scheme

| Device / Service | IP Address | Subnet | Gateway |
|:---|:---|:---|:---|
| Router | `192.168.20.1` | `/24` | *None* |
| Firewall | `192.168.20.2` | `/24` | `192.168.20.1` |
| Private Cloud (OpenStack) | `192.168.20.5` | `/24` | `192.168.20.2` |
| Database (DB) | `192.168.20.3` | `/24` | `192.168.20.2` |
| Web Server | `192.168.20.6` | `/24` | `192.168.20.2` |
| DHCP Server | `192.168.20.4` | `/24` | `192.168.20.2` |
| Normal User (Client) | `192.168.20.101` (DHCP Pool) | `/24` | `192.168.20.2` |

---

## 🛠️ Infrastructure Configuration & Services Setup

### 1. Data Centre (Web & DB Server Setup)
* **OS Environment:** Ubuntu Server
* **Network Settings (`/etc/netplan/00-installer-config.yaml`):**
  * Web Server: `192.168.20.6` (Gateway: `192.168.20.2`)
  * DB Server: `192.168.20.3` (Gateway: `192.168.20.2`)

#### A. DB Server Setup (MySQL)
1. Install and run MySQL Server:
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install mysql-server -y
