# Windows Active Directory + Linux Domain Join Lab

## Project Overview

This project documents a small enterprise-style identity lab using **Windows Server Active Directory** and an **Ubuntu Linux client**. The goal was to build a domain controller, configure DNS/Kerberos discovery, and join a Linux machine to the domain using **realmd, SSSD, Kerberos, and adcli**.

The final domain used in this lab was:

```text
dental.lab
```

## Lab Goals

- Deploy a Windows Server domain controller
- Configure Active Directory Domain Services and DNS
- Build a basic dentist office OU/user/group structure
- Configure Ubuntu DNS to use the domain controller
- Join Ubuntu to Active Directory
- Verify centralized identity lookup from Linux

## Environment

| Component | Details |
|---|---|
| Hypervisor | VirtualBox |
| Domain Controller | Windows Server |
| Domain | `dental.lab` |
| DC IP | `192.168.56.101` |
| Linux Client | Ubuntu |
| Linux Auth Stack | realmd, SSSD, Kerberos, adcli |
| Network | Host-only adapter for AD traffic, NAT used only when package installation was needed |

## Final Architecture

```text
Windows Server Domain Controller
  ├── Active Directory Domain Services
  ├── DNS
  ├── Kerberos / KDC
  └── dental.lab

Ubuntu Linux Client
  ├── DNS points to 192.168.56.101
  ├── realmd discovers dental.lab
  ├── adcli joins the domain
  └── SSSD resolves AD users/groups
```

## Screenshots

### 1. Active Directory Domain Services Role
![AD DS role selected](screenshots/01-ad-ds-role-selected.png)

### 2. Domain Controller Static IP Configuration
![Domain controller static IP](screenshots/02-domain-controller-static-ip.png)

### 3. Ubuntu DNS Resolver Pointing to Domain Controller
![Ubuntu DNS resolver](screenshots/06-ubuntu-dns-resolver-dc.png)

### 4. DNS Lookup Test from Ubuntu
![Ubuntu DNS lookup](screenshots/07-ubuntu-dns-lookup-dc.png)

### 5. Realm Discovery of `dental.lab`
![realm discover dental.lab](screenshots/08-realm-discover-dental-lab.png)

### 6. Successful Linux Domain Join
![domain join success](screenshots/09-domain-join-success.png)

### 7. Realm List and AD User Lookup
![realm list and AD user lookup](screenshots/10-realm-list-and-ad-user-lookup.png)

## Key Commands Used

### Ubuntu package installation

```bash
sudo apt update
sudo apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit krb5-user -y
```

### Verify DNS resolution

```bash
nslookup wins25.dental.lab 192.168.56.101
dig _ldap._tcp.dental.lab SRV @192.168.56.101
dig _kerberos._tcp.dental.lab SRV @192.168.56.101
```

### Discover the domain

```bash
realm discover dental.lab
```

### Join Linux to Active Directory

```bash
sudo realm join dental.lab -U 'Administrator@DENTAL.LAB' -v
```

### Verify domain membership

```bash
realm list
id Administrator@dental.lab
```

## AD Structure Built

A small dentist office structure was created to model role-based identity management:

```text
Dental Office
├── Users
│   ├── Dentists
│   ├── IT
│   └── Receptionists
├── Groups
└── Computers
```

Example role groups:

```text
Dental-Dentists
Dental-IT
Dental-Receptionists
```

## Troubleshooting Notes

During the lab, the original domain name used was `lab.local`. This caused Linux discovery issues because `.local` can conflict with mDNS/Avahi behavior on Linux systems. The domain was rebuilt as `dental.lab`, which resolved the discovery and join problems.

A few older screenshots from the first attempt are included in the screenshot folder as archive evidence, but the final working configuration is based on `dental.lab`.

## Skills Demonstrated

- Windows Server administration
- Active Directory Domain Services deployment
- DNS and SRV record troubleshooting
- Linux domain joining with realmd/adcli
- SSSD and Kerberos-based authentication
- VirtualBox lab networking
- Cross-platform identity management

## Resume Bullet

> Built a Windows Server Active Directory lab and joined an Ubuntu Linux client to the domain using realmd, SSSD, Kerberos, and adcli, demonstrating centralized cross-platform authentication and DNS/Kerberos troubleshooting.

