# Azure-Active-Directory-Helpdesk-Lab
Active Directory home lab in Microsoft Azure with a Windows Server 2022 domain controller, a domain-joined Windows 11 Client, PowerShell user and group checks, and Help Desk tickets for a department transfer and a sign-in failure.



<img width="1434" height="954" alt="Screenshot 2026-12-16 at 12 28 43 PM" src="https://github.com/user-attachments/assets/3de01a07-88d3-4217-bfb4-3b03cba55348" />
Created the lab's virtual network 



<img width="1941" height="767" alt="Screenshot 2026-12-16 at 1 05 55 PM" src="https://github.com/user-attachments/assets/44fc319e-3fb7-46e6-92a6-73bef35ccb2b" />
Deployed the DC01 server



<img width="3432" height="1792" alt="image" src="https://github.com/user-attachments/assets/9170c3a1-a496-4ec8-b16f-b87c64ca86ac" />
Restricted remote access to one source address 



<img width="3432" height="1792" alt="image" src="https://github.com/user-attachments/assets/b7fdff5d-f81c-4b11-9d07-f9701c230d47" />
Assigned DC01 a Static private address



<img width="2878" height="1678" alt="image" src="https://github.com/user-attachments/assets/2622cc5c-4703-415c-8094-b969eb84942a" />
Prepared a separate Active Directory data Volume (F:)



<img width="2788" height="2214" alt="image" src="https://github.com/user-attachments/assets/aa73cec1-758b-4c69-90d7-3876e8f1748a" />
Installed Active Directory Domain Services 



<img width="2788" height="2214" alt="image" src="https://github.com/user-attachments/assets/a3b6fa91-5b92-4bcb-9789-2e7e16d3d68b" />
Placed the Active Directory database, logs, and System Volume on F:



<img width="2788" height="2044" alt="image" src="https://github.com/user-attachments/assets/edf228d1-78b5-4f12-a077-bd820a29af0f" />
Pointed the network's DNS to DC01



<img width="2788" height="2044" alt="image" src="https://github.com/user-attachments/assets/1ed1c218-cb51-4064-8edb-aa7fdb2dd6b3" />
Took clean disk snapshots as a post-setup restore point 



<img width="3170" height="2042" alt="image" src="https://github.com/user-attachments/assets/04a8f53c-6965-4319-ab97-f18814a76331" />
Built the Organizational Unit structure in Lab.local



<img width="3216" height="2092" alt="image" src="https://github.com/user-attachments/assets/9dd28495-fa35-4af9-93aa-8f0b9344741d" />
Verified that 23 user accounts exist with PowerShell, alongside a preview of the source CSV file 



<img width="3216" height="2092" alt="image" src="https://github.com/user-attachments/assets/98e11424-0121-461c-9a7a-7cd043538091" />
Verified group membership: IT: 8 personnel, HR: 7 personnel, and Finance: 8 personnel



<img width="3216" height="1826" alt="image" src="https://github.com/user-attachments/assets/ea6f326d-d898-4780-a285-b7507dd73ee2" />
Deployed the Client01 test machine 



<img width="3216" height="1934" alt="image" src="https://github.com/user-attachments/assets/a2f46f34-5c06-4096-a895-3330ece26a57" />
Assigned Client01 a Static private address 



<img width="3216" height="2088" alt="image" src="https://github.com/user-attachments/assets/6427443a-5c99-4134-8e24-0cf4f7ca87e9" />
Confirmed that Client01 uses DC01 for DNS



<img width="3216" height="2088" alt="image" src="https://github.com/user-attachments/assets/6b93d538-6661-4988-abc6-f96b63332131" />
Tested name lookup and Lightweight Directory Access Protocol on port 389, then joined Lab.local



<img width="3216" height="2088" alt="image" src="https://github.com/user-attachments/assets/53d473ce-4e45-491e-8bd6-4608486f7711" />
Verified that Client01 is in the lab's Computers container 



<img width="3216" height="2088" alt="image" src="https://github.com/user-attachments/assets/04c8152b-446c-4cbb-9389-0b496e4f1ef6" />
Allowed domain users to connect via Remote Desktop Protocol 



<img width="3216" height="2088" alt="image" src="https://github.com/user-attachments/assets/1cbdb476-b9ef-4ca3-a9c2-c199b8a81d6f" />
Sign-In blocked by a required password change (Error Code: 0x1207)



<img width="3216" height="2132" alt="image" src="https://github.com/user-attachments/assets/27cd24c0-f00f-4227-bef0-7db22868c2d7" />
Cleared the requirement for user accessibility 



<img width="2874" height="1688" alt="image" src="https://github.com/user-attachments/assets/cda19edb-e5e9-4d7c-9b40-0f38048eb94c" />
Verified domain sign-in as Lab\twilliams

Help Desk Ticket 2 

<img width="1500" height="815" alt="Screenshot 2026-12-22 at 1 54 35 PM" src="https://github.com/user-attachments/assets/6bc5f232-1a11-4000-ae94-1d9cc706428c" />
Move Grace Kim from the Human Resources department to the Finance department   

<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 11 38 PM" src="https://github.com/user-attachments/assets/f3e0037f-f71a-4a75-98b4-50955fd4990a" />
Grace Kim's membership in GRP-HR

<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 18 06 PM" src="https://github.com/user-attachments/assets/2d8b8fa7-8e61-4265-8929-ecf5cf88e331" />
Use of PowerShell Commands for the move and the new membership 

<img width="1500" height="925" alt="Screenshot 2026-12-22 at 2 19 12 PM" src="https://github.com/user-attachments/assets/58ef995c-5ee2-403a-8b17-c22667a2b0de" />
Grace Kim membership moved into GRP-Finance 
