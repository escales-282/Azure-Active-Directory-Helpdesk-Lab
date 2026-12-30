# Active Directory Helpdesk Lab (Microsoft Azure)

An enterprise-style Active Directory home lab built in **Microsoft Azure**, featuring a **Windows Server 2022 Domain Controller (`DC01`)**, a domain-joined **Windows 11 workstation (`Client01`)**, **PowerShell** user/group auditing, and simulated **Tier 1 / Tier 2 Help Desk tickets** for RDP sign-in troubleshooting and a department transfer.

---

## Architecture & Technologies Used
* **Cloud Infrastructure:** Microsoft Azure (Virtual Network, Network Security Groups, Static Private IPs, Managed Disks & Snapshots)
* **Identity & Directory Services:** Windows Server 2022, Active Directory Domain Services (`Lab.local`), DNS, Organizational Units (OUs), Security Groups (`GRP-HR`, `GRP-Finance`, `GRP-IT`)
* **Client Endpoint:** Windows 11 Pro (`Client01`)
* **Administration & Automation:** PowerShell (`ActiveDirectory` module), Active Directory Users and Computers (ADUC), Remote Desktop Protocol (RDP)

---

## Phase 1: Azure Networking & Domain Controller (`DC01`) Setup

### 1. Virtual Network & Security Hardening
Created an isolated Azure Virtual Network for the lab environment, deployed the Windows Server 2022 virtual machine (`DC01`), locked down inbound remote access via Network Security Group (NSG) rules to a single trusted source IP address, and assigned `DC01` a static private IP.

**Created the lab's virtual network**
<img width="1434" height="954" alt="Screenshot 2026-12-16 at 12 28 43 PM" src="https://github.com/user-attachments/assets/1ee1660d-ef1b-433d-8c63-687bc73b358b" />


**Deployed the DC01 server**
<img width="1941" height="767" alt="Screenshot 2026-12-16 at 1 05 55 PM" src="https://github.com/user-attachments/assets/0dc6dc2f-7cd9-488b-af2f-b4b856eb0017" />

**Restricted remote access to one source address**
<img width="1716" height="896" alt="Screenshot 2026-12-16 at 1 10 33 PM" src="https://github.com/user-attachments/assets/9ea54282-71de-41af-83ae-2393650cf898" />

**Assigned DC01 a Static private address**
<img width="1716" height="896" alt="Screenshot 2026-12-16 at 1 14 21 PM" src="https://github.com/user-attachments/assets/f1642b37-356a-417a-8bc9-4a09699f561a" />

---

### 2. Dedicated AD Storage & Domain Promotion (`Lab.local`)
Attached and initialized a dedicated data volume (`F:`) to isolate the Active Directory database (`NTDS`), log files, and `SYSVOL` from the OS drive, promoted `DC01` to a Domain Controller, updated VNet DNS settings to point to `DC01`, and captured clean disk snapshots as a baseline restore point.

**Prepared a separate Active Directory data Volume (F:)**
<img width="1439" height="839" alt="Screenshot 2026-12-16 at 5 12 10 PM" src="https://github.com/user-attachments/assets/fff0c48e-3a78-4cfa-83c7-daab813beb6c" />

**Installed Active Directory Domain Services**
<img width="1394" height="1107" alt="Screenshot 2026-12-17 at 5 24 30 PM" src="https://github.com/user-attachments/assets/77687678-96cc-4a5d-bf87-ee9cab7f6775" />

**Placed the Active Directory database, logs, and System Volume on F:**
<img width="1394" height="1107" alt="Screenshot 2026-12-17 at 5 40 25 PM" src="https://github.com/user-attachments/assets/a2d0944c-48c5-4368-8803-24894c618581" />

**Pointed the network's DNS to DC01**
<img width="1394" height="1022" alt="Screenshot 2026-12-17 at 5 53 59 PM" src="https://github.com/user-attachments/assets/f445f985-7547-4588-abc5-bbcfcab2b100" />

**Took clean disk snapshots as a post-setup restore point**
<img width="1394" height="1022" alt="Screenshot 2026-12-17 at 6 06 13 PM" src="https://github.com/user-attachments/assets/ebaa6aec-276a-494c-aa79-932d5bf7c39a" />

---

## Phase 2: Identity Provisioning & PowerShell Verification

Designed a structured Organizational Unit (OU) hierarchy in `Lab.local` and validated bulk user provisioning (23 user accounts imported from CSV) alongside department security group memberships (`IT`: 8, `HR`: 7, `Finance`: 8) using PowerShell.

**Built the Organizational Unit structure in Lab.local**
<img width="1585" height="1021" alt="Screenshot 2026-12-18 at 2 15 50 PM" src="https://github.com/user-attachments/assets/73602f0a-f7e7-44fa-9757-ef00532d92d5" />

**Verified that 23 user accounts exist with PowerShell, alongside a preview of the source CSV file**
<img width="1608" height="1046" alt="Screenshot 2026-12-21 at 2 56 16 PM" src="https://github.com/user-attachments/assets/d5243f48-cb13-4f69-9fad-5e08308f7a29" />

**Verified group membership: IT: 8 personnel, HR: 7 personnel, and Finance: 8 personnel**
<img width="1608" height="1046" alt="Screenshot 2026-12-21 at 2 58 17 PM" src="https://github.com/user-attachments/assets/b91d69fb-e6b1-44df-a304-e757243b6e66" />

---

## Phase 3: Windows 11 Workstation (`Client01`) Deployment & Domain Join

Deployed a Windows 11 test client (`Client01`), assigned it a static private IP, verified DNS resolution and LDAP connectivity (`TCP/389`) to `DC01`, joined the machine to `Lab.local`, and confirmed its computer object inside Active Directory.

**Deployed the Client01 test machine**
<img width="1608" height="913" alt="Screenshot 2026-12-21 at 4 10 28 PM" src="https://github.com/user-attachments/assets/e04b9e62-1fa5-4e5b-8f6e-f6faed91a5be" />

**Assigned Client01 a Static private address**
<img width="1608" height="967" alt="Screenshot 2026-12-21 at 4 17 19 PM" src="https://github.com/user-attachments/assets/a87b3ecf-7131-464c-832d-ee4a9272a9a2" />

**Confirmed that Client01 uses DC01 for DNS**
<img width="1608" height="1044" alt="Screenshot 2026-12-21 at 5 15 32 PM" src="https://github.com/user-attachments/assets/6aff08c8-01a8-48c0-a300-9594261e8b9b" />

**Tested name lookup and Lightweight Directory Access Protocol on port 389, then joined Lab.local**
<img width="1608" height="1044" alt="Screenshot 2026-12-21 at 5 24 24 PM" src="https://github.com/user-attachments/assets/12bcc6c3-bf0f-462e-a971-f63f08d7794c" />

**Verified that Client01 is in the lab's Computers container**
<img width="1608" height="1044" alt="Screenshot 2026-12-21 at 5 38 06 PM" src="https://github.com/user-attachments/assets/764b0ec5-4b73-46f6-b6d4-d038057e93a2" />

---

## Phase 4: Help Desk Ticket Simulations & Troubleshooting

### Ticket #1: Remote Desktop Access & Sign-In Failure (`Error Code: 0x1207`)
* **Issue:** Standard domain user `Lab\twilliams` was unable to sign into `Client01` via RDP.
* **Root Cause:** 
  1. Domain users lacked Remote Desktop login permissions on `Client01`.
  2. The account had the *"User must change password at next logon"* flag enabled, which blocks Network Level Authentication (NLA) over RDP with **Error Code `0x1207`**.
* **Resolution:** Granted domain users RDP access on `Client01`, cleared the initial password-change requirement in Active Directory, and verified a successful domain desktop login as `Lab\twilliams`.

**Allowed domain users to connect via Remote Desktop Protocol**
<img width="1608" height="1044" alt="Screenshot 2026-12-21 at 5 41 35 PM" src="https://github.com/user-attachments/assets/4b624916-0315-4bde-b3ea-513d792a2768" />

**Sign-In blocked by a required password change (Error Code: 0x1207)**
<img width="1608" height="1044" alt="Screenshot 2026-12-21 at 6 03 47 PM" src="https://github.com/user-attachments/assets/b058b0df-8738-43c7-91b7-b76e9108f08b" />

**Cleared the requirement for user accessibility**
<img width="1608" height="1066" alt="Screenshot 2026-12-21 at 6 12 31 PM" src="https://github.com/user-attachments/assets/d93dcdbd-4ac8-42d2-b418-b1225ac96a6a" />

**Verified domain sign-in as Lab\twilliams**
<img width="1437" height="844" alt="Screenshot 2026-12-21 at 6 17 45 PM" src="https://github.com/user-attachments/assets/d4712ee3-ad5e-406b-9713-238fb7691c00" />

---

### Ticket #2: Employee Department Transfer (Grace Kim: HR → Finance)
* **Request:** Transfer user **Grace Kim** from the Human Resources department to the Finance department, updating her Organizational Unit placement, user attributes, and security group permissions.
* **Action Taken:** 
  1. Verified Grace Kim's initial membership in `GRP-HR` and HR OU placement.
  2. Used **PowerShell** to move her user object to the Finance OU, update her department attribute, remove her from `GRP-HR`, and add her to `GRP-Finance` (enforcing least-privilege role transition).
  3. Audited group membership via PowerShell to confirm she was cleanly transitioned into `GRP-Finance`.

**Move Grace Kim from the Human Resources department to the Finance department**
<img width="1500" height="815" alt="Screenshot 2026-12-22 at 1 54 35 PM" src="https://github.com/user-attachments/assets/872b8f7d-4985-4060-931f-5fdb7954be65" />

**Grace Kim's initial membership in GRP-HR**
<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 11 38 PM" src="https://github.com/user-attachments/assets/e67836bc-d80e-4b28-b94e-328cc8fa1041" />

**Use of PowerShell commands for the OU move, attribute update, and group reassignment**
<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 18 06 PM" src="https://github.com/user-attachments/assets/5a1fb708-ebdb-46bd-b422-b7490a69c561" />

**Verified Grace Kim's updated membership in GRP-Finance**
<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 19 12 PM" src="https://github.com/user-attachments/assets/d8008622-8a00-4cef-852a-a34435244fdc" />

---

## Key Skills Demonstrated
* **Infrastructure & Identity Deployment:** Built an Active Directory forest (`Lab.local`) from scratch in Azure following best practices (separate `NTDS`/`SYSVOL` data volume, static IPs, custom VNet DNS, NSG restrictions, and VM disk snapshots).
* **Identity Lifecycle & RBAC Management:** Executed employee department transfers using PowerShell (`Move-ADObject`, `Set-ADUser`, `Remove-ADGroupMember`, `Add-ADGroupMember`) to revoke old permissions and assign new department access.
* **Endpoint & Authentication Troubleshooting:** Diagnosed DNS/LDAP (`TCP/389`) connectivity and resolved RDP NLA sign-in error `0x1207`.
