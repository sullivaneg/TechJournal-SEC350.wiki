# Objective
We are adding nginx-emma, traveler-emma, edge01-emma and dhcp-emma to our environment.

# Updates to the environment
* RW is gone; reuse that WAN IP address for Traveler
* FW1 is gone; reuse WAN IP for Edge01 and configure interfaces just as you did for FW1
Web01 is history; replaced with a new Nginx web server using same IP as Web01
* You have a new server to assign DHCP addresses within the LAN (pick your own IP in the LAN segment)
* WKS01 obtains a leased IP from DHCP

# Network Assignments

| Hostname | OS | IP | Gateway | Location | Description |
| :---- | :---- | :---- | :---- | :---- | :---- |
| traveler-emma | Windows | 10.0.17.30 | 10.0.17.2 | WAN /24 | Road Warrior |
| edge01-emma | vyos | WAN (eth0): 10.0.17.130<br> DMZ (eth1): 172.16.50.2<br> LAN (eth2): 172.16.150.2 |  | WAN /24<br> DMZ /29<br> LAN /24<br> | Firewall \- Has 3 different interfaces for WAN, LAN, DMZ |
| nginx-emma | Ubuntu Linux | 172.16.50.3 | 172.16.50.2 | DMZ /29 | Web Server |
| mgmt01-emma | Ubuntu Linux | 172.16.150.10 | 172.16.150.2 | LAN /24 | Management |
| wks01-emma | Windows 2019 Desktop | 172.16.150.50 | 172.16.150.2 | LAN /24 | End User Workstation |
| fw-mgmt-emma | vyos | LAN (eth0): 172.16.150.3<br> MGMT (eth1): 172.16.200.2 |  | LAN /24<br> MGMT /28 | Firewall between LAN and MGMT |
| mgmt02-emma | Windows 2019 Desktop | 172.16.200.11 | 172.16.200.2 | MGMT /28 | LAN Management |
| wazuh-emma | Ubuntu Linux | 172.16.200.10 | 172.16.200.2 | MGMT /28 | Ubuntu Server taking over for log01 |
| ca-emma |   | 172.16.200.12 | 172.16.200.2 |  | |

<img width="705" height="551" alt="image" src="https://github.com/user-attachments/assets/e2f08bf6-e6b3-4d5e-8f25-c12a8e01e6b2" />

***
# Edge01 - Network Configuration
**Goal:** Add three network interfaces; one for WAN, LAN, and DMZ. On the WAN interface, the upstream gateway and DNS should be assigned to the class gateway: 10.0.17.2

**[My Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#configuring-routing-on-fw01)**
