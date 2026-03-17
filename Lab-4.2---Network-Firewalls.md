# Objective
In this lab we are going to manage traffic between the LAN, DMZ, WAN and MGMT networks by implementing Firewall functionality.

# Current Infrastructure

| Hostname | OS | IP | Gateway | Location | Description |
| :---- | :---- | :---- | :---- | :---- | :---- |
| rw01-emma | Ubuntu Linux | 10.0.17.30 | 10.0.17.2 | WAN /24 | Road Warrior |
| fw01-emma | vyos | WAN (eth0): 10.0.17.130<br> DMZ (eth1): 172.16.50.2<br> LAN (eth2): 172.16.150.2 |  | WAN /24<br> DMZ /29<br> LAN /24<br> | Firewall \- Has 3 different interfaces for WAN, LAN, DMZ |
| web01-emma | Rocky Linux | 172.16.50.3 | 172.16.50.2 | DMZ /29 | Web Server |
| mgmt01-emma | Ubuntu Linux | 172.16.150.10 | 172.16.150.2 | LAN /24 | Management |
| wks01-emma | Windows 2019 Desktop | 172.16.150.50 | 172.16.150.2 | LAN /24 | End User Workstation |
| fw-mgmt-emma | vyos | LAN (eth0): 172.16.150.3<br> MGMT (eth1): 172.16.200.2 |  | LAN /24<br> MGMT /28 | Firewall between LAN and MGMT |
| mgmt02-emma | Windows 2019 Desktop | 172.16.200.11 | 172.16.200.2 | MGMT /28 | LAN Management |
| wazuh-emma | Ubuntu Linux | 172.16.200.10 | 172.16.200.2 | MGMT /28 | Ubuntu Server taking over for log01 |

***
# Prerequisites
## rw01 can ping web01 via its static route, rw01 can browse to web01
<img width="1042" height="774" alt="image" src="https://github.com/user-attachments/assets/df8d4b46-5505-4f61-b9cf-5db4be76f8b6" />

## wks01 can browse web01
## wks01 can browse wazuh
## wks01 can ping wazuh