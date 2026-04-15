# Overview
We are going to put Wazuh on our MGMT02 Boxes.

***
# MGMT02
**Goals:**
    * Install AD DS on MGMT02
    * Join WKS1 to your new domain

1. Navigate to `Server Manager` -> `Manage` -> `Add Roles and Features` -> `Active Directory Domain Services`
2. `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` 
3. `Install-ADDSForest -DomainName emma.local`
4. Add a New Domain Admin: `AD Users and Computers` -> `Emma.local` -> `Users` -> `new` -> `user`
    * Add to Domain Admins 

## Firewall Rules
```
set firewall group port-group TCP-FOR-AD description "TCP PORTS FOR MGMT AD JOIN"
set firewall group port-group TCP-FOR-AD port (# or range)
```

<img width="704" height="322" alt="Screenshot 2026-04-14 at 11 58 11 PM" src="https://github.com/user-attachments/assets/6681d651-1c20-487f-a710-ee8eb07327ab" /><br>

```
set firewall group port-group UDP-FOR-AD description "UDP PORTS FOR MGMT AD JOIN"
set firewall group port-group UDP-FOR-AD port (# or range)
```
<img width="639" height="197" alt="Screenshot 2026-04-15 at 12 03 23 AM" src="https://github.com/user-attachments/assets/2c191390-f75a-4c57-8493-13020ccc05fc" /><br>

```
set firewall ipv4 name LAN-to-MGMT rule 50 description "ALLOW TCP AD JOINS FOR MGMT"
set firewall ipv4 name LAN-to-MGMT rule 50 action accept
set firewall ipv4 name LAN-to-MGMT rule 50 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 50 destination group port-group TCP-FOR-AD

set firewall ipv4 name LAN-to-MGMT rule 51 description "ALLOW UDP AD JOINS FOR MGMT"
set firewall ipv4 name LAN-to-MGMT rule 51 action accept
set firewall ipv4 name LAN-to-MGMT rule 51 protocol udp
set firewall ipv4 name LAN-to-MGMT rule 51 destination group port-group UDP-FOR-AD
```

```
set firewall ipv4 name MGMT-to-LAN rule 30 description "ALLOW TCP AD JOINS FOR MGMT"
set firewall ipv4 name MGMT-to-LAN rule 30 action accept
set firewall ipv4 name MGMT-to-LAN rule 30 protocol tcp
set firewall ipv4 name MGMT-to-LAN rule 30 destination group port-group TCP-FOR-AD

set firewall ipv4 name MGMT-to-LAN rule 31 description "ALLOW UDP AD JOINS FOR MGMT"
set firewall ipv4 name MGMT-to-LAN rule 31 action accept
set firewall ipv4 name MGMT-to-LAN rule 31 protocol udp
set firewall ipv4 name MGMT-to-LAN rule 31 destination group port-group UDP-FOR-AD
```

## Domain Joining Wks01
1. Change DNS on WKS01 to point at MGMT02
2. `Control Panel` -> `System & Security` -> `System` -> `Change Settings` -> `Change Computer name, domain, and workgroup to domain name`<br>
<img width="327" height="394" alt="Screenshot 2026-04-15 at 1 08 24 AM" src="https://github.com/user-attachments/assets/f692c60c-dc0f-4ed4-a0de-d1819cf8213a" /><br>
3. YAY<br>
<img width="279" height="152" alt="Screenshot 2026-04-15 at 1 09 03 AM" src="https://github.com/user-attachments/assets/1c55c735-c33b-49fb-bdfc-50c436286272" /><br>

## Wazuh on WKS01 and MGMT02
1. Make a temp rule:<br>
```
set firewall ipv4 name LAN-to-MGMT rule 999 description "temp rule for wazuh add"
set firewall ipv4 name LAN-to-MGMT rule 999 action accept
set firewall ipv4 name MGMT-to-LAN rule 999 description "temp rule for wazuh add"
set firewall ipv4 name MGMT-to-LAN rule 999 action accept
```

2. Create a new wazuh group called `windows`
3. Copy the command `Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows'`
