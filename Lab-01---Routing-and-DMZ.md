# Overview
"We are going to build this architecture one step at a time.  Our tasks will include establishing a host on the WAN called rw01 (road warrior 1), configuring a firewall and adding two hosts to our DMZ network."

<img width="589" height="563" alt="image" src="https://github.com/user-attachments/assets/e8236ac4-87aa-44a3-ba38-75ce7d13fdd8" />

# Overview and Checklist
1. Rw01: This is the “road warrior” linux laptop.  A computer that sits outside your organization's network
    * Add sudo user
    * Configure IP configuration (ip, mask, gateway etc.)
    * Configure IP route to direct certain traffic to the organization’s DMZ

2. Fw01: This is a vyos router/firewall that connects the SEC-350 (ISP), DMZ, and LAN networks
    * Add and set adapters in proxmox
    * Configure hostname
    * Configure ip address configuration per the 3 interfaces
    * Set default routing rules
    * Set DNS forwarding and forwarding rules
    * Set NAT rules

3. Web01: This is the organization's Rocky web server in the DMZ
    * Add user, set password, add to sudo (wheel) group
    * Set hostname
    * Set ip configuration (static) including Gateway and DNS
    * Set firewall rules
    * Configure as a web server
    * Configure as rsyslog client

4. Log01: This is the organization’s Rocky log server (in DMZ for now)
    * Add user, set password, add to sudo (wheel) group
    * Set hostname
    * Set ip configuration (static) including Gateway and DNS
    * Set firewall rules
    * Configure as rsyslog server

***

# Configuring rw01
rw01 is a Linux system based upon Ubuntu (xubuntu) that will be used to test your firewall defenses. 


