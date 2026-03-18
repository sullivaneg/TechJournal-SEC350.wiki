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

# Updated Network Diagram

***
# Remove Static Route from rw01
* `sudo ip route del 172.16.50.0/29`

# Port Forwarding
"We've worked with NAT source rules when dealing with traffic from inside the network going out to the WAN.  Now we are going to add a NAT destination rule (a.k.a. port forwarding) so that any port 80 traffic coming to our firewall's WAN/eth0 interface will be forwarded on to web01. 
* The destination port refers to the port received by eth0 on fw1
* The inbound interface is eth0/WAN
* The address received is "translated" and forwarded to web01 port 80"

```
set nat destination rule 10 description "PORT FORWARD HTTP to WEB01"
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 destination port 80
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```
### Test that it worked
<img width="578" height="239" alt="image" src="https://github.com/user-attachments/assets/ecd0c949-8a32-452f-927b-6b57a123ff30" />

# Configure the Jump Box
"A Jump Box is a system, normally exposing SSH, RDP or a VPN port to a less secure network.  It is typically located within a DMZ and is used as an initial access point for remote administration.  Once authenticated to the Jump Box, you can leverage its position in the network to pivot to internal systems (so can an attacker).  It is regularly used in industry when someone needs network access.  The Jump Box needs to be resistant to Bruteforce password attacks and be watched like a hawk. Its access to internal networks should be restricted to what it needs and no more. We are going to deploy one of these to the DMZ for our external web admin to use when administering the web server."

We are going to be configuring the jump box to have the following characteristics
* Network: DMZ Network
* IP Address: 172.16.50.4/29
* hostname: jump-emma
* Create named user sudo’er account
**Check any of my other labs for box set ups**

### IP 
<img width="355" height="261" alt="image" src="https://github.com/user-attachments/assets/069c2951-5d93-4c78-84cc-263adfb870e3" />

# Firewalls and SSH
1. Adjust the firewall rules from LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ.
* We've already done this<br>
<img width="491" height="199" alt="image" src="https://github.com/user-attachments/assets/42668df5-191c-4497-adb4-a6e899e6578c" /><br>

2. Make sure that fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0)
* `set service ssh listen-address 172.16.150.2`


# Key Generation on rw01
1. `ssh-keygen -t ed25519 -f ~/keys/jump_access_key -C "rw01-to-jump access key"`
2. Add to ssh-agent -> `eval "$(ssh-agent -s)"` -> `ssh-add ~/keys/jump_access_key`
3. Copy the Key to jump (sshed into both boxes from mgmt01)
  * `mkdir ~/.ssh`
  * `sudo nano ~/.ssh/authorized_keys` -> paste in PUBLIC key
  * `sudo chown emma:emma /home/emma/.ssh/authorized_keys`
  * `sudo chmod 600 /home/emma/.ssh/authorize dkeys`
 
# Creating a passwordless user 
1. Create the user
```
sudo useradd -m -s /bin/bash emma-jump
sudo passwd -S emma-jump
```
2. Set up ssh for new user
``` 
sudo mkdir /home/emma-jump/.ssh
sudo touch /home/emma-jump/.ssh/authorized_keys
sudo chmod 700 /home/emma-jump/.ssh
sudo chmod 600 /home/emma-jump/.ssh/authorized_keys
sudo chown -R emma-jump:emma-jump /home/emma-jump/.ssh
```
3. Get the public key on rw01 -> `cat ~/keys/jump_access_key.pub`
4. Paste it into jump -> `sudo nano /home/emma-jump/.ssh/authorized_keys'

# Port Forward TCP/22 -> Jump
1. Create a port forward for tcp/22 on the firewall and have it redirected to jump
```
configure

set nat destination rule 20 description "PORT FORWARD SSH to JUMP"
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
```
2. Adjust WAN-TO-DMZ to allow SSH from WAN into jump
```
set firewall ipv4 name WAN-to-DMZ rule 20 description "ALLOW SSH FROM WAN to JUMP"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
```

3. Attempt your SSH from web01 to your fw01's eth0 address. Make sure to tell ssh which keys to use.  -> `ssh -i ~/keys/jump_access_key emma-jump@10.0.17.130`

# Reflection
