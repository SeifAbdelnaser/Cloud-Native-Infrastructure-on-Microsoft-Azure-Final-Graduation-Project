# ☁️ Cloud-Native Infrastructure on Microsoft Azure

> A cloud-native enterprise infrastructure deployed on Microsoft Azure, integrating Windows Server 2022, Ubuntu Server, Active Directory, Azure Networking, Nginx Reverse Proxy, Docker, and enterprise storage services.

![Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D6?style=for-the-badge&logo=windows)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?style=for-the-badge&logo=ubuntu)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Windows-blue?style=for-the-badge)

---

## 📌 Overview

This project demonstrates the design and implementation of a **Cloud-Native Enterprise Infrastructure** on Microsoft Azure.

The environment simulates a production-ready enterprise network where Windows and Linux platforms operate under a unified infrastructure, providing centralized identity management, secure networking, highly available web services, enterprise file sharing, containerized workloads, and backup archiving on the Linux host.

---

## 🎯 Project Objectives

- Deploy secure Azure cloud infrastructure
- Build an Active Directory environment
- Integrate Linux with Active Directory
- Configure enterprise storage services
- Implement Layer 7 Load Balancing
- Deploy containerized workloads
- Back up the shared data and the web content, and keep a copy off the source server

---

## 🏗 Architecture

### Infrastructure Overview

```
                    Microsoft Azure

                Azure Virtual Network
                 192.168.1.0/24
                        │
        ┌───────────────┴────────────────┐
        │                                │
  Server Subnet                    Client Subnet
        │                                │
        │                          Windows 11
        │
 ┌───────────────┐
 │ Primary DC    │
 │ Windows 2022  │
 │ AD DS + DNS   │
 │ IIS           │
 └───────────────┘
          │
          │ Replication
          │
 ┌───────────────┐
 │ Additional DC │
 │ Windows Core  │
 │ IIS           │
 └───────────────┘
          │
          │
 ┌────────────────────────────┐
 │ Ubuntu Server              │
 │                            │
 │ • Nginx Reverse Proxy      │
 │ • Samba                    │
 │ • Docker                   │
 │ • Backup Archiving         │
 │ • Linux AD Integration     │
 └────────────────────────────┘
```

---

## 🖼 Architecture Diagram

![Architecture Diagram](Screenshots/Architecture%20Diagram.jpeg)

---

## 📄 Documents

- [Lab manual (PDF, 7 pages)](docs/lab-manual.pdf) - the project brief the work was built against: requirements, architecture mapping and verification targets.
- [Presentation deck (PDF, 27 slides)](docs/presentation/cloud-native-project-presentation.pdf) - the graduation project presentation.
- The `Scripts/` folder is mostly the stock configuration files that ship with cron, nginx and Samba on Ubuntu, kept for reference. The exception is the end of `smb.conf.txt`, where the project's Departments share is appended; the nginx settings the project actually used are in the reverse proxy screenshot, not in that folder.

---

## 🖥 Virtual Machines

| Machine | Role |
|---------|------|
| PDC | Active Directory, DNS, IIS |
| ADC | Additional Domain Controller, IIS |
| Ubuntu Server | Nginx, Samba, Docker, Backup |
| Windows 11 | Domain Client |

---

## 🌐 Azure Infrastructure

- Azure Virtual Network
- Network Security Groups (NSGs)
- Server Subnet
- Client Subnet
- Static IP Assignment
- Firewall Rules

---

## 🔐 Identity Management

- Active Directory Domain Services
- DNS
- Organizational Units
- Security Groups
- Group Policy Objects (GPO)
- Password Policies
- Account Lockout Policy
- Remote Desktop Policy

---

## 🐧 Linux Integration

Ubuntu Server joined to Active Directory using:

- Kerberos
- SSSD
- Realmd
- Samba
- Winbind

---

## 📂 Storage Services

Implemented:

- Samba File Server
- Access Control Lists (ACLs)
- Sticky Bit
- File Screening
- Storage Quotas

---

## 🌍 Web Services

The project uses a Layer 7 Reverse Proxy.

```
Internet

     │

www.final.local

     │

 Nginx Reverse Proxy

     │

 ┌─────────────┐
 │             │
PDC IIS     ADC IIS
```

Features:

- Nginx Reverse Proxy
- IIS
- Load Balancing
- Health Checks

---

## 🐳 Docker

Docker Engine deployed on Ubuntu Server for containerized workloads.

Features

- Container Isolation
- Persistent Storage
- Automation

---

## 💾 Backup & Recovery

Backup was run by hand on the Ubuntu server: a tar archive of the Samba share and the web root, written to a separate backup mount and then checked. The two screenshots under Backup Archive show the command and the archive it produced.

- Compressed archives with tar and gzip
- Backup written to a separate mount, off the source server
- Archive checked after the run

There is no cron job or timer for it in this repository, so nothing here shows a scheduled run.

---

## 📷 Screenshots

### Azure Infrastructure

![Azure virtual network showing the servers subnet with the domain controllers and the client machines](Screenshots/screenshots/V-NET%20Structure.jpeg)

![Static private IP address configured on the PDC network interface](Screenshots/screenshots/Azure-Infra.jpeg)

![Inbound NSG rules allowing RDP, SSH, HTTP and HTTPS, with a deny rule for a management range](Screenshots/screenshots/Azure-NSG.jpeg)

![Port 3389 reachability tests from the PDC to the other servers](Screenshots/screenshots/Test-Connection_PDC.jpeg)

### Active Directory

![Active Directory Users and Computers showing the departmental OUs and the joined computers](Screenshots/screenshots/AD-Users%20and%20Computers.jpeg)

![Server Manager on the PDC showing the domain, the static IP and the Windows Server 2022 build](Screenshots/screenshots/PDC-Server.jpeg)

![id and su for a domain user on the Linux server, showing the Active Directory SIDs and groups](Screenshots/screenshots/Authentications.jpeg)

![Active Directory Administrative Center with the Enable Recycle Bin action for the domain](Screenshots/screenshots/Group%20Policy%20-%20Enable%20Recycle%20Bin.jpeg)

### Group Policy

![Account lockout policy: four invalid attempts, a sixty minute lockout and the same reset window](Screenshots/screenshots/Group%20Policy%20-%20Account%20Lockout%20Thresholds.jpeg)

![Password policy: three passwords remembered, sixty day maximum age, six character minimum with complexity](Screenshots/screenshots/Group%20Policy%20-%20Password%20Constraints.jpeg)

![Remote Desktop policy enabled for domain users](Screenshots/screenshots/Group%20Policy%20-%20Enable%20RDP.jpeg)

![Drive map preference assigning the M: drive to the Departments share](Screenshots/screenshots/Group%20Policy%20-%20Automated%20Drive%20Provisioning.jpeg)

![Inbound firewall rules created by policy, allowing Remote Desktop on TCP 3389](Screenshots/screenshots/Group%20Policy%20-%20Inbound%20Rule%20RDP.jpeg)

![Control Panel and PC settings blocked for users by policy](Screenshots/screenshots/Group%20Policy%20-%20Prohibit%20access%20Control%20Pannel.jpeg)

![All removable storage classes denied by policy](Screenshots/screenshots/Group%20Policy%20-%20Removable%20Storage%20Access.jpeg)

### DNS

![Forward lookup zone for Final.Local with the PDC, ADC and www host records](Screenshots/screenshots/DNS%20Manager.jpeg)

![Ping tests from the Windows 11 client to the PDC, the ADC and the web server](Screenshots/screenshots/Test-Connection_Client.jpeg)

### Samba

![smb.conf Departments share with veto files blocking executables and media](Screenshots/screenshots/Samba%20File%20Server.jpeg)

![getfacl on the Departments share showing the Active Directory group ACLs and the sticky bit](Screenshots/screenshots/Advanced%20Data%20Governance%20ACLs.jpeg)

![repquota report showing the per-user storage limits on the share](Screenshots/screenshots/Storage%20Quota%20Assignment.jpeg)

![Attempt to create a .exe inside the share refused with permission denied](Screenshots/screenshots/ntelligent%20File%20Screening.jpeg)

### Nginx Reverse Proxy

![Nginx site configuration with an upstream of both IIS backends and the proxy headers](Screenshots/screenshots/REVERSE%20PROXY.jpeg)

![www.final.local served through Nginx, showing the IIS backend page](Screenshots/screenshots/IIS%20Backends%20Behind%20&%20Nginx%20Front%20Door.jpeg)

![Repeated requests alternating between the PDC and ADC backends, with the X-Backend-Server header](Screenshots/screenshots/Traffic%20Distributed%20Across%20Both%20Backends.jpeg)

### Docker

![docker ps showing the nginx container running and published on port 8080](Screenshots/screenshots/CONTAINERIZATION%20-%20Docker.jpeg)

### Backup Archive

![tar archive of the shares and the web root written to the backup mount](Screenshots/screenshots/Backup.jpeg)

![The archive opened as binary, confirming the backup is compressed rather than plain files](Screenshots/screenshots/Backup-Encrepted.jpeg)

## 🧪 Validation

✔ Active Directory Authentication

✔ Linux Domain Join

✔ Samba File Access

✔ Layer 7 Load Balancing

✔ File Screening

✔ Storage Quotas

✔ Docker Deployment

✔ Backup archive created and checked

---

## 🛠 Technologies

- Microsoft Azure
- Windows Server 2022
- Ubuntu Server 24.04
- Active Directory
- DNS
- Group Policy
- Azure Virtual Network
- Network Security Groups
- Samba
- Nginx
- Docker
- IIS
- Kerberos
- SSSD
- Linux ACL
- Bash
- tar and gzip

---

## 📚 Skills Demonstrated

- Cloud Infrastructure
- Windows Administration
- Linux Administration
- Identity Management
- Azure Networking
- Storage Administration
- High Availability
- Backup and archiving on Linux
- Technical Documentation

---

## 👥 Team

Developed as the final project for the **System Administration Internship at Education For Employment (EFE)**.

---

## 🧑‍💻 My Part

In this project I owned Active Directory and DNS, the cloud servers themselves, and the Azure virtual network and NSG behind them, along with the policies that apply to them. I also took part in the backup work on the Ubuntu server, which was shared work rather than mine alone.

---

## 👨‍💻 Author

**Seif Abdelnaser**

- [LinkedIn](https://www.linkedin.com/in/seif-abdelnaser-7a3b03226)
- [GitHub](https://github.com/SeifAbdelnaser)

More of my hands-on work: [Red Hat Enterprise Linux Labs](https://github.com/SeifAbdelnaser/RedHat-Linux-Labs) - RHCSA-level RHEL labs.

--------------------------------------------------------------------------------------------------------------------------------------
