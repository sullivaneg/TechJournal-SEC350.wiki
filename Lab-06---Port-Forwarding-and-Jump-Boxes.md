# Objective
"rw01 has a bit too much information about our internal DMZ network.  Specifically, rw01 knows the internal routing for our DMZ and used this information to create a static route from SEC350-WAN to the DMZ.  A better alternative is to mask the presence of the DMZ altogether with NAT destination rules."

# Current Structure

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
# Remove Static Route from rw01
* `sudo ip route del 172.16.50.0/29`

# 
