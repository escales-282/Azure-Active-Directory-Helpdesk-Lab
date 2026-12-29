# Active Directory Helpdesk Lab (Microsoft Azure)

An enterprise-style Active Directory home lab built in **Microsoft Azure**, featuring a **Windows Server 2022 Domain Controller (`DC01`)**, a domain-joined **Windows 11 workstation (`Client01`)**, **PowerShell** user/group auditing, and simulated **Tier 1 / Tier 2 Help Desk tickets** for RDP sign-in troubleshooting and a department transfer [0.1.2].

---

## Architecture & Technologies Used
* **Cloud Infrastructure:** Microsoft Azure (Virtual Network, Network Security Groups, Static Private IPs, Managed Disks & Snapshots) [0.1.2]
* **Identity & Directory Services:** Windows Server 2022, Active Directory Domain Services (`Lab.local`), DNS, Organizational Units (OUs), Security Groups (`GRP-HR`, `GRP-Finance`, `GRP-IT`) [0.1.2]
* **Client Endpoint:** Windows 11 Pro (`Client01`) [0.1.2]
* **Administration & Automation:** PowerShell (`ActiveDirectory` module), Active Directory Users and Computers (ADUC), Remote Desktop Protocol (RDP) [0.1.2]

---

## Phase 1: Azure Networking & Domain Controller (`DC01`) Setup

### 1. Virtual Network & Security Hardening
Created an isolated Azure Virtual Network for the lab environment, deployed the Windows Server 2022 virtual machine (`DC01`), locked down inbound remote access via Network Security Group (NSG) rules to a single trusted source IP address, and assigned `DC01` a static private IP [0.1.2].

**Created the lab's virtual network** [0.1.2]
<img width="1434" height="954" alt="Screenshot 2026-12-16 at 12 28 43 PM" src="https://github.com" /> [0.1.2]

**Deployed the DC01 server** [0.1.2]
<img width="1941" height="767" alt="Screenshot 2026-12-16 at 1 05 55 PM" src="https://github.com" /> [0.1.2]

**Restricted remote access to one source address** [0.1.2]
<img width="3432" height="1792" alt="image" src="https://github.com" /> [0.1.2]

**Assigned DC01 a Static private address** [0.1.2]
<img width="3432" height="1792" alt="image" src="https://github.com" /> [0.1.2]

---

### 2. Dedicated AD Storage & Domain Promotion (`Lab.local`)
Attached and initialized a dedicated data volume (`F:`) to isolate the Active Directory database (`NTDS`), log files, and `SYSVOL` from the OS drive, promoted `DC01` to a Domain Controller, updated VNet DNS settings to point to `DC01`, and captured clean disk snapshots as a baseline restore point [0.1.2].

**Prepared a separate Active Directory data Volume (F:)** [0.1.2]
<img width="2878" height="1678" alt="image" src="https://github.com" /> [0.1.2]

**Installed Active Directory Domain Services** [0.1.2]
<img width="2788" height="2214" alt="image" src="https://github.com" /> [0.1.2]

**Placed the Active Directory database, logs, and System Volume on F:** [0.1.2]
<img width="2788" height="2214" alt="image" src="https://github.com" /> [0.1.2]

**Pointed the network's DNS to DC01** [0.1.2]
<img width="2788" height="2044" alt="image" src="https://github.com" /> [0.1.2]

**Took clean disk snapshots as a post-setup restore point** [0.1.2]
<img width="2788" height="2044" alt="image" src="https://github.com" /> [0.1.2]

---

## Phase 2: Identity Provisioning & PowerShell Verification

Designed a structured Organizational Unit (OU) hierarchy in `Lab.local` and validated bulk user provisioning (23 user accounts imported from CSV) alongside department security group memberships (`IT`: 8, `HR`: 7, `Finance`: 8) using PowerShell [0.1.2].

**Built the Organizational Unit structure in Lab.local** [0.1.2]
<img width="3170" height="2042" alt="image" src="https://github.com" /> [0.1.2]

**Verified that 23 user accounts exist with PowerShell, alongside a preview of the source CSV file** [0.1.2]
<img width="3216" height="2092" alt="image" src="https://github.com" /> [0.1.2]

**Verified group membership: IT: 8 personnel, HR: 7 personnel, and Finance: 8 personnel** [0.1.2]
<img width="3216" height="2092" alt="image" src="https://github.com" /> [0.1.2]

---

## Phase 3: Windows 11 Workstation (`Client01`) Deployment & Domain Join

Deployed a Windows 11 test client (`Client01`), assigned it a static private IP, verified DNS resolution and LDAP connectivity (`TCP/389`) to `DC01`, joined the machine to `Lab.local`, and confirmed its computer object inside Active Directory [0.1.2].

**Deployed the Client01 test machine** [0.1.2]
<img width="3216" height="1826" alt="image" src="https://github.com" /> [0.1.2]

**Assigned Client01 a Static private address** [0.1.2]
<img width="3216" height="1934" alt="image" src="https://github.com" /> [0.1.2]

**Confirmed that Client01 uses DC01 for DNS** [0.1.2]
<img width="3216" height="2088" alt="image" src="https://github.com" /> [0.1.2]

**Tested name lookup and Lightweight Directory Access Protocol on port 389, then joined Lab.local** [0.1.2]
<img width="3216" height="2088" alt="image" src="https://github.com" /> [0.1.2]

**Verified that Client01 is in the lab's Computers container** [0.1.2]
<img width="3216" height="2088" alt="image" src="https://github.com" /> [0.1.2]

---

## Phase 4: Help Desk Ticket Simulations & Troubleshooting

### Ticket #1: Remote Desktop Access & Sign-In Failure (`Error Code: 0x1207`)
* **Issue:** Standard domain user `Lab\twilliams` was unable to sign into `Client01` via RDP [0.1.2].
* **Root Cause:** 
  1. Domain users lacked Remote Desktop login permissions on `Client01` [0.1.2].
  2. The account had the *"User must change password at next logon"* flag enabled, which blocks Network Level Authentication (NLA) over RDP with **Error Code `0x1207`** [0.1.2].
* **Resolution:** Granted domain users RDP access on `Client01`, cleared the initial password-change requirement in Active Directory, and verified a successful domain desktop login as `Lab\twilliams` [0.1.2].

**Allowed domain users to connect via Remote Desktop Protocol** [0.1.2]
<img width="3216" height="2088" alt="image" src="https://github.com" /> [0.1.2]

**Sign-In blocked by a required password change (Error Code: 0x1207)** [0.1.2]
<img width="3216" height="2088" alt="image" src="https://github.com" /> [0.1.2]

**Cleared the requirement for user accessibility** [0.1.2]
<img width="3216" height="2132" alt="image" src="https://github.com" /> [0.1.2]

**Verified domain sign-in as Lab\twilliams** [0.1.2]
<img width="2874" height="1688" alt="image" src="https://github.com" /> [0.1.2]

---

### Ticket #2: Employee Department Transfer (Grace Kim: HR → Finance)
* **Request:** Transfer user **Grace Kim** from the Human Resources department to the Finance department, updating her Organizational Unit placement, user attributes, and security group permissions [0.1.2].
* **Action Taken:** 
  1. Verified Grace Kim's initial membership in `GRP-HR` and HR OU placement [0.1.2].
  2. Used **PowerShell** to move her user object to the Finance OU, update her department attribute, remove her from `GRP-HR`, and add her to `GRP-Finance` (enforcing least-privilege role transition) [0.1.2].
  3. Audited group membership via PowerShell to confirm she was cleanly transitioned into `GRP-Finance` [0.1.2].

**Move Grace Kim from the Human Resources department to the Finance department** [0.1.2]
<img width="1500" height="815" alt="Screenshot 2026-12-22 at 1 54 35 PM" src="https://github.com" /> [0.1.2]

**Grace Kim's initial membership in GRP-HR** [0.1.2]
<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 11 38 PM" src="https://github.com" /> [0.1.2]

**Use of PowerShell commands for the OU move, attribute update, and group reassignment** [0.1.2]
<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 18 06 PM" src="https://github.com" /> [0.1.2]

**Verified Grace Kim's updated membership in GRP-Finance** [0.1.2]
<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 19 12 PM" src="https://github.com" /> [0.1.2]

---

## Key Skills Demonstrated
* **Infrastructure & Identity Deployment:** Built an Active Directory forest (`Lab.local`) from scratch in Azure following best practices (separate `NTDS`/`SYSVOL` data volume, static IPs, custom VNet DNS, NSG restrictions, and VM disk snapshots) [0.1.2].
* **Identity Lifecycle & RBAC Management:** Executed employee department transfers using PowerShell (`Move-ADObject`, `Set-ADUser`, `Remove-ADGroupMember`, `Add-ADGroupMember`) to revoke old permissions and assign new department access [0.1.2].
* **Endpoint & Authentication Troubleshooting:** Diagnosed DNS/LDAP (`TCP/389`) connectivity and resolved RDP NLA sign-in error `0x1207` [0.1.2].
