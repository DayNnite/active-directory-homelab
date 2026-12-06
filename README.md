# Active Directory Homelab: Windows Server 2025 Domain Controller

![Windows Server 2025](https://img.shields.io/badge/Windows%20Server-2025%20Datacenter-0078D6?logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-AD%20DS-blue)
![DNS](https://img.shields.io/badge/DNS-AD--Integrated-green)
![Hypervisor](https://img.shields.io/badge/Hypervisor-UTM-orange)
![Status](https://img.shields.io/badge/Status-Phase%201%20Complete-brightgreen)

A hands-on lab where I built a working Active Directory domain from scratch on a virtual machine. I installed Windows Server 2025, deployed AD DS, DNS, and Group Policy Management, and promoted the server to the first domain controller of a new forest. The goal is to practice the work IT Support and Helpdesk teams do every day: managing users, groups, computers, and policies in an enterprise Windows environment.

---

## Table of Contents

- [Lab Objectives](#lab-objectives)
- [Lab Environment](#lab-environment)
- [Network & Domain Design](#network--domain-design)
- [Build Walkthrough](#build-walkthrough)
  - [Step 1: Create the VM in UTM](#step-1-create-the-vm-in-utm)
  - [Step 2: Install Windows Server 2025 (Desktop Experience)](#step-2-install-windows-server-2025-desktop-experience)
  - [Step 3: Add Roles and Features](#step-3-add-roles-and-features)
  - [Step 4: Promote the Server to a Domain Controller](#step-4-promote-the-server-to-a-domain-controller)
- [Post-Deployment Verification](#post-deployment-verification)
- [Troubleshooting & Lessons Learned](#troubleshooting--lessons-learned)
- [Skills Demonstrated](#skills-demonstrated)
- [Next Steps / Planned Lab Expansion](#next-steps--planned-lab-expansion)

---

## Lab Objectives

- Deploy a Windows Server 2025 virtual machine on a macOS host.
- Install and configure **Active Directory Domain Services (AD DS)**, **DNS Server**, and **Group Policy Management**.
- Create a new forest and root domain (`corp.lab.local`) with `DC01` as its first domain controller.
- Record real installation problems and how I fixed them.
- Build a base for later work: OUs, user and group management, domain-joined clients, and GPOs.

---

## Lab Environment

### Host Machine

| Component | Specification |
|---|---|
| Model | 2019 16-inch MacBook Pro |
| CPU | Intel Core i9 |
| Memory | 16 GB RAM |
| Host OS | macOS |
| Hypervisor | UTM (QEMU backend with Apple Hypervisor.framework acceleration) |
| Guest Integration | UTM / SPICE Guest Tools |

### Domain Controller VM

| Setting | Value |
|---|---|
| Hostname | `DC01` |
| Operating System | Windows Server 2025 Datacenter (Desktop Experience) |
| Memory | 4 GB |
| Storage | 60 GB virtual disk |
| Roles | Active Directory Domain Services, DNS Server |
| Features | Group Policy Management |

> **Resource planning:** I gave the DC 4 GB of the host's 16 GB. That leaves room for macOS and a Windows 11 client VM later, which is the next phase.

---

## Network & Domain Design

| Item | Value |
|---|---|
| Forest / Root Domain (FQDN) | `corp.lab.local` |
| NetBIOS Domain Name | `CORP` |
| Domain Controller | `DC01.corp.lab.local` |
| DNS | AD-integrated DNS hosted on `DC01` |
| Deployment Type | New forest (first DC in the environment) |

```
                ┌──────────────────────────────────────────┐
                │      MacBook Pro (macOS) + UTM           │
                │                                          │
                │   ┌──────────────────────────────────┐   │
                │   │  DC01 (Windows Server 2025)      │   │
                │   │  • AD DS  • DNS  • GPMC          │   │
                │   │  Domain: corp.lab.local (CORP)   │   │
                │   └──────────────────────────────────┘   │
                │                                          │
                │   ┌──────────────────────────────────┐   │
                │   │  CLIENT01 (Windows 11), planned  │   │
                │   │  Domain-joined workstation       │   │
                │   └──────────────────────────────────┘   │
                └──────────────────────────────────────────┘
```

> **Design note:** Microsoft recommends a domain name you own (for example `ad.example.com`) for production. The `.local` suffix is also used by multicast DNS (Bonjour on macOS), so it can cause name-resolution conflicts. I accepted this for an isolated lab. In a real deployment I would use a subdomain of a registered domain.

---

## Build Walkthrough

### Step 1: Create the VM in UTM

1. Created a new **Virtualize** VM in UTM, selected **Windows**, and attached the Windows Server 2025 ISO.
2. Assigned **4 GB RAM** and a **60 GB** virtual disk.
3. Booted the VM from the ISO. *(See [Troubleshooting #1](#1-vm-booted-to-the-uefi-shell-prompt) for the UEFI Shell issue I hit here.)*

### Step 2: Install Windows Server 2025 (Desktop Experience)

1. Selected **Windows Server 2025 Datacenter (Desktop Experience)** so I could manage the server through Server Manager and the GUI tools.
2. Did a clean custom install on the 60 GB disk.
3. **Ejected the ISO after the first reboot** so the VM booted from disk and didn't restart Windows Setup. *(See [Troubleshooting #3](#3-preventing-a-windows-setup-boot-loop).)*
4. Installed **UTM / SPICE Guest Tools** for display scaling, clipboard sharing, and better VM performance.
5. Renamed the computer to **`DC01`** before installing any roles. Renaming a server after it becomes a domain controller is harder.

### Step 3: Add Roles and Features

Opened **Server Manager → Manage → Add Roles and Features**.

**3a. Installation type:** chose **Role-based or feature-based installation** with `DC01` as the destination server.

![Add Roles and Features Wizard: Role-based installation on DC01](images/01-role-based-install.png)

**3b. Server role:** selected **Active Directory Domain Services** and accepted the required management tools.

![Selecting the Active Directory Domain Services role](images/02-adds-role-selection.png)

**3c. Features:** confirmed **Group Policy Management** (GPMC) so I can create and link GPOs from the DC.

![Confirming the Group Policy Management feature](images/03-group-policy-feature.png)

### Step 4: Promote the Server to a Domain Controller

After the role installed, I clicked **Promote this server to a domain controller** in the Server Manager notification and went through the **AD DS Configuration Wizard**:

| Wizard Page | Configuration |
|---|---|
| Deployment Configuration | **Add a new forest**, root domain `corp.lab.local` |
| Domain Controller Options | **DNS Server** and **Global Catalog (GC)** enabled; DSRM password set |
| DNS Options | No DNS delegation (see below) |
| Additional Options | NetBIOS domain name: `CORP` |
| Paths | Default locations for the AD database, logs, and SYSVOL |
| Prerequisites Check | Passed, then installed and restarted |

**Expected DNS delegation warning:**

![AD DS Configuration Wizard showing the expected DNS delegation warning](images/04-dns-delegation-warning.png)

The wizard warned: *"A delegation for this DNS server cannot be created because the authoritative parent zone cannot be found."* This is **expected** for a new root domain. `corp.lab.local` has no parent zone to delegate from (nobody hosts a `local` zone), so the wizard can't create one. Delegation only matters when you're joining an existing DNS setup. I left **Create DNS delegation** unchecked and continued.

> **Interview talking point:** Telling an expected warning apart from a real error is a key troubleshooting skill. I read the full message and checked it against how DNS works before going ahead.

---

## Post-Deployment Verification

After the promotion reboot, these commands check the health of the domain and DNS. They're also in [`scripts/verify-dc.ps1`](scripts/verify-dc.ps1).

```powershell
# Domain and forest information
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, DomainMode, PDCEmulator
Get-ADForest | Select-Object Name, ForestMode, SchemaMaster

# Core AD services should be Running
Get-Service NTDS, DNS, Netlogon, KDC, W32Time | Select-Object Name, Status

# The DC's SRV records must exist in DNS for clients to find the domain
Resolve-DnsName -Name _ldap._tcp.dc._msdcs.corp.lab.local -Type SRV

# Domain controller diagnostics (quiet mode shows only errors)
dcdiag /q
```

---

## Troubleshooting & Lessons Learned

Full details are in [`troubleshooting-log.md`](troubleshooting-log.md).

### 1. VM booted to the UEFI `Shell>` prompt

| | |
|---|---|
| **Symptom** | The VM went to a UEFI `Shell>` prompt instead of starting Windows Setup. |
| **Root Cause** | I missed the short *"Press any key to boot from CD or DVD"* window, so the firmware found nothing bootable and fell back to the UEFI shell. |
| **Resolution** | Typed `exit` to leave the shell, opened the **UEFI Boot Manager**, picked the CD/DVD (ISO) device by hand, and pressed a key right away at the prompt. |
| **Lesson** | Know the UEFI boot order and the Boot Manager. The same issue shows up on physical hardware when imaging machines. |

### 2. Installed Server Core by mistake

| | |
|---|---|
| **Symptom** | After installation the server booted to the **SConfig** command-line menu with no desktop. |
| **Root Cause** | I picked the default **Windows Server 2025 Datacenter** image, which is **Server Core**, instead of **Datacenter (Desktop Experience)**. |
| **Resolution** | Rebooted into Windows Setup, **deleted the existing partitions**, and did a clean install of **Datacenter (Desktop Experience)** so I could manage it in the GUI. |
| **Lesson** | Read the edition list carefully. You can't switch from Server Core to Desktop Experience in place on modern Windows Server, so a wrong pick means reinstalling. Server Core is still worth knowing because it has a smaller attack surface and is used in production. |

### 3. Preventing a Windows Setup boot loop

| | |
|---|---|
| **Symptom / Risk** | With the ISO still attached, the VM could boot back into Windows Setup after the first reboot. |
| **Root Cause** | The virtual CD/DVD drive was still first in the boot path with installation media mounted. |
| **Resolution** | **Ejected the ISO** in UTM after the file copy finished and before the reboot, so the VM booted from the new installation on disk. |
| **Lesson** | Remove installation media after setup, on VMs and physical machines alike. |

---

## Skills Demonstrated

- **Virtualization:** creating and sizing a VM, attaching and ejecting ISOs, installing guest tools, managing host resources
- **Windows Server administration:** choosing an edition (Core vs. Desktop Experience), Server Manager, Add Roles and Features Wizard
- **Active Directory:** creating a new forest and domain, promoting a domain controller, NetBIOS and FQDN naming
- **DNS:** AD-integrated DNS, understanding DNS delegation, SRV record checks
- **Group Policy:** installing GPMC to prepare for GPO management
- **Troubleshooting:** UEFI boot issues, recovering from a wrong install, reading warnings vs. errors
- **Documentation:** written runbook-style build steps and a troubleshooting log

---

## Next Steps / Planned Lab Expansion

- [ ] **Network hardening for DC01:** assign a static IPv4 address and point DC01's DNS to itself (`127.0.0.1` / its own IP), then set a DNS forwarder for internet name resolution
- [ ] **Organizational Unit (OU) structure:** build an OU layout such as `CORP > Users`, `Computers`, `Groups`, `Service Accounts`, with departments like IT, HR, and Sales
- [ ] **User & group management:** create users and security groups in ADUC and with PowerShell (`New-ADUser`, bulk import from CSV), following AGDLP group nesting
- [ ] **Helpdesk scenarios:** practice password resets, account unlocks, disabling departed users, and moving objects between OUs
- [ ] **Windows 11 client VM (`CLIENT01`):** deploy it, point its DNS to DC01, join it to `corp.lab.local`, and test domain logons
- [ ] **Group Policy Objects (GPOs):** set password and account lockout policy, map drives, set a desktop wallpaper, restrict Control Panel, and test with `gpupdate /force` and `gpresult /r`
- [ ] **File services:** create departmental shared folders with NTFS and share permissions controlled by AD security groups
- [ ] **DHCP Server:** install and authorize DHCP on DC01 and configure a scope for lab clients
- [ ] **Backup & recovery:** practice taking VM snapshots and restoring a deleted AD object with the AD Recycle Bin

---

## Repository Structure

```
active-directory-homelab/
├── README.md                  # Project overview and build walkthrough (this file)
├── troubleshooting-log.md     # Detailed issue log: symptoms, root causes, fixes
├── scripts/
│   └── verify-dc.ps1          # PowerShell health checks for DC01 / corp.lab.local
└── images/
    ├── 01-role-based-install.png
    ├── 02-adds-role-selection.png
    ├── 03-group-policy-feature.png
    └── 04-dns-delegation-warning.png
```

---

*This lab is an isolated learning environment. All names, domains, and credentials are lab-only and not used in production.*
