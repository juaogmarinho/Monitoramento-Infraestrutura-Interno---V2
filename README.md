# Infrastructure Monitoring Platform

### Zabbix • Grafana • Hyper-V • SMTP

<p align="center">
  <img src="https://img.shields.io/badge/Status-Em%20Produção-success?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Monitoring-Zabbix-red?style=for-the-badge&logo=zabbix"/>
  <img src="https://img.shields.io/badge/Dashboard-Grafana-orange?style=for-the-badge&logo=grafana"/>
  <img src="https://img.shields.io/badge/Virtualization-Hyper--V-blue?style=for-the-badge&logo=windows"/>
  <img src="https://img.shields.io/badge/OS-Ubuntu-E95420?style=for-the-badge&logo=ubuntu"/>
</p>

---

## 📸 Screenshots

### 🖥️ Server Monitoring

<p align="center">
  <img src="https://i.imgur.com/W96T2kV.png" width="900"/>
</p>

### 🖨️ Printer Monitoring

<p align="center">
  <img src="https://i.imgur.com/BqbBxdp.png" width="900"/>
  <img src="https://i.imgur.com/yBAV9Pf.png" width="900"/>

</p>

---

## 🧠 About the Project
 
This project provides a centralized, real-time view of the IT infrastructure using **Zabbix** and **Grafana**, enabling continuous monitoring of servers, services, and network printers.
 
In addition to traditional monitoring, an **SMTP-based integration** was implemented to automatically collect and display **printer toner levels**, making it easier to track consumables and plan replacements proactively.

The platform enables monitoring of:

* 🖥️ Servers (CPU, momory and uptime)
* 🧾 Internal Services
* 🖨️ Network Printers
* 🟢 Printer Toner Levels (via SMTP)
* 📊 Real-Time Performance Metrics

---

## 🏗️ Solution Architecture

```mermaid
graph LR
    A[Servers / Printers / Devices] --> B[Zabbix]
    B --> C[Database]
    C --> D[Grafana]
    D --> E[Web Dashboard]
```

---

## 🧩 Technology Stack

| Technology           | Purpose                                                        |
| -------------------- | -------------------------------------------------------------- |
| 🔴 **Zabbix**        | Monitoring and Data Collection                                 |
| 🟠 **Grafana**       | Dashboards and Data Visualization                              |
| 🔵 **Hyper-V**       | Virtualization Platform                                        |
| 🟢 **Ubuntu Server** | Grafana Hosting                                                |
| 📧 **SMTP**          | Printer Toner Information Collection                           |

---

## ⚙️ Features

### 🖥️ Server Monitoring
- ✔ Online/Offline Status
- ✔ CPU Usage
- ✔ Memory Usage
- ✔ System Uptime

### 🧾 Internal Services
- ✔ File Server
- ✔ Print Server
- ✔ Corporate Services
 
### 🖨️ Printer Monitoring
- ✔ Real-Time Status
- ✔ IP Address
- ✔ Serial Number
- ✔ Location
- ✔ Toner Percentage
- ✔ Automated Data Collection via SMTP
 
---

## 🚀 Depolyment Guide

### 🔧 Prerequisities
* Hyper-V Enabled
* ISO Ubuntu Server
* Zabbix Appliance or manual installation
* Grafana

---

### 1️⃣ Create the Virtual Machines
* VM 1: **Zabbix Server**
* VM 2: **Ubuntu Server + Grafana**

---

### 2️⃣ Install Grafana
```bash
sudo apt update
sudo apt install grafana -y
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```

Access Grafana through:

```
http://<SERVER_IP>:3000
```

---

### 3️⃣ Integrate Grafana with Zabbix
- Install the Zabbix Plugin for Grafana
- Configure the Data Source
- Connect to the Zabbix Database

---

### 4️⃣ Configure Printer Monitoring
- Add printers to Zabbix
- Configure toner information collection via SMTP
- Display toner levels on Grafana dashboards

---

## 📊 Available Dashboards
- 📍 Infrastructure Overview
- 🖥️ Hyper-V Servers
- 🖨️ Printers by Location
- 🟢 Printer Toner Levels
- ⚡ Performance Metrics

---

## 🔐 Security
- 🔒 Controlled Internal Environment
- 🔒 Authenticated Grafana Access
- 🔒 Continuous Monitoring

---

## 📈 Roadmap
* [ ] Email / Teams / Slack Alerts
* [ ] Network Monitoring (Switches and Routers)
* [ ] Docker Containerization
* [ ] External API Integration
* [ ] Public Read-Only Dashboard

---

## ⭐ Project Highlights
* 📊 Modern and Intuitive Dashboard
* ⚡ Real-Time Monitoring
* 🖨️ Printer Toner Tracking via SMTP
* 🔄 Highly Scalable Architecture
* 🔌 Easy Integration with New Devices
  
---

## 📁 Repository Structure
```text
📦 infrastructure-monitoring
┣ 📂 assets
┃ ┣ 📄 servers.png
┃ ┗ 📄 printers.png
┣ 📄 README.md

---

## 📜 License
 
This project may be used for educational purposes and internal corporate environments.
