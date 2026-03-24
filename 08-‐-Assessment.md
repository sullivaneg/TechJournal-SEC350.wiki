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
| dhcp-emma | Ubuntu Linux  | 172.16.150.20 | 172.16.150.2 | LAN /24 | DHCP Server |
| jump-emma | Ubuntu Linux | 172.16.50.4 | 172.16.50.2 | DMZ /24 | Jump Box |

<img width="705" height="551" alt="image" src="https://github.com/user-attachments/assets/e2f08bf6-e6b3-4d5e-8f25-c12a8e01e6b2" />

***
# Edge01 - Network Configuration
**Goal:** Add three network interfaces; one for WAN, LAN, and DMZ. On the WAN interface, the upstream gateway and DNS should be assigned to the class gateway: 10.0.17.2
  * Set your Hostname to edge01-your name ✅
  * Configure gateway, dns and all three ip addresses ✅
  * Set NAT source rules so that DMZ and LAN hosts are masqueraded by the WAN interface, don't forget to include the MGMT source network ✅
  * Forward DNS requests from DMZ and LAN interfaces and their networks. ✅ Don't forget to also accept MGMT traffic. ✅
  * on edge01 Add RIP, advertising the DMZ Network ✅ (you may need to restart fw-mgmt for this relationship to work) ✅


**[My Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#configuring-routing-on-fw01)**

## Step 1: Adjust the Network Adapter Settings
* net0 = WAN
* net1 = DMZ
* net2 = LAN<br>

<img width="570" height="77" alt="image" src="https://github.com/user-attachments/assets/48e0aeab-958e-4b28-82cb-871fab345bea" />

## Step 2: Setting Hostname and User information
1. ```configure``` 
2. Set system hostname: `set system host-name edge01-emma`
3. Set Username: `set system login user emma`
4. Change password for emma: `set system login user emma authentication plaintext-password <password>`
5. Change password for vyos: `set system login user vyos authentication plaintext-password <password>`
6. ```commit``` -> ```save``` -> ```exit```
7. Log out and then back in

## Step 3: Interface Assignment
### Step 3.1: Configuring Descriptions
1. ```show interfaces```
2. WAN Assignment -> eth0 -> `set interfaces ethernet eth0 description SEC350-WAN`
3. DMZ Assignment -> eth1 -> `set interfaces ethernet eth1 description SEC350-DMZ`
4. LAN Assignment -> eth2 -> `set interfaces ethernet eth2 description SEC350-LAN```
5. `commit` -> `save` -> `exit`
6. `show interfaces`<br>
<img width="722" height="157" alt="image" src="https://github.com/user-attachments/assets/3bd1f62f-9eef-45cd-88bc-149c279c1472" />

### Step 3.2: Configuring interface addresses
1. ```configure```
2. ```set interfaces ethernet eth0 address 10.0.17.130/24```
3. ```set interfaces ethernet eth1 address 172.16.50.2/29```
4. ```set interfaces ethernet eth2 address 172.16.150.2/24```
5. `show interfaces` -> No DHCP address, perfect!<br>
<img width="677" height="367" alt="image" src="https://github.com/user-attachments/assets/cee8f941-160b-4a47-8e5b-818be9f55ba9" />

## Step 4: Gateway and DNS
1. ```configure```
2. ```set protocols static route 0.0.0.0/0 next-hop 10.0.17.2```
3. ```set system name-server 10.0.17.2```
4. `commit` -> `save`

## Step 5: NAT and DNS Forwarding
### Step 5.1: NAT FROM DMZ to WAN
1. ```configure``` -> ```set nat source rule 10 description "NAT FROM DMZ to WAN"```
2. ```set nat source rule 10 outbound-interface name eth0```
3. ```set nat source rule 10 source address 172.16.50.0/29```
4. ```set nat source rule 10 translation address masquerade```
5. ```commit``` -> ```save```

### Step 5.2: DNS Forwarding for DMZ
1. ```set service dns forwarding listen-address 172.16.50.2```
2. ```set service dns forwarding allow-from 172.16.50.0/29```
3. ```set service dns forwarding system```
4. ```commit``` -> ```save```

### Step 5.3: NAT FROM LAN to WAN
1. ```configure``` -> ```set nat source rule 20 description "NAT FROM LAN to WAN"```
2. ```set nat source rule 20 outbound-interface name eth0```
3. ```set nat source rule 20 source address 172.16.150.0/24```
4. ```set nat source rule 20 translation address masquerade```
5. ```commit``` -> ```save```

### Step 5.4: DNS Forwarding for LAN
1. ```set service dns forwarding listen-address 172.16.150.2```
2. ```set service dns forwarding allow-from 172.16.150.0/24```
3. ```commit``` -> ```save```

### Step 5.5: NAT FROM MGMT to LAN
1. ```configure``` -> ```set nat source rule 30 description "NAT FROM MGMT to WAN"```
2. ```set nat source rule 30 outbound-interface name eth0```
3. ```set nat source rule 30 source address 172.16.200.0/28```
4. ```set nat source rule 30 translation address masquerade```
5. ```commit``` -> ```save```

### Step 5.6: Test Connectivity from MGMT
* **Note**: DNS Forwarding for MGMT is on fw-mgmt
1. Connectivity Test from MGMT01-emma<br>
<img width="735" height="270" alt="image" src="https://github.com/user-attachments/assets/a7dfa9cb-fd36-4b70-94e2-26d29599b99c" />

## Step 6: RIP
### Step 6.1: Add RIP to edge01 and advertise the DMZ Network
1. `set protocols rip interface eth2`
2. `set protocols rip network 172.16.50.0/29`
3. ```commit``` -> ```save```

### Step 6.2: Add RIP to eth0(LAN) and advertise the MGMT network
*** 
# nginx
**Goals:**<br>
  * Network Segment:  SEC350-DMZ ✅
  * Set your hostname to nginx-yourname ✅
  * Configure networking ✅
  * Create a sudo user with your name ✅
  * Install and enable nginx, delete the default welcome page, create an index page with your hostname as its content ✅

**[My Tech Journal Entry: Configuring Web01](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#configuring-web01)**<br>
**[My Tech Journal Entry: Jump Box and Netplan](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-06---Port-Forwarding-and-Jump-Boxes#configure-the-jump-box)**

## Step 1: Basic Settings
### Step 1.1: Adjust the Network Adapter Settings
1. nginx should be in the SEC350-DMZ network segment

### Step 1.2: Setting Hostname and User information
1. Set Hostname: `sudo hostnamectl set-hostname nginx-emma`
2. Change DNS: `sudo vi /etc/hosts` -> 127.0.0.1 nginx-emma
3. Change Root Password: `sudo passwd`
4. Add Named User `sudo adduser emma` -> Add to Sudo group `sudo usermod -aG sudo emma`
5. Exit out and log back in

### Step 1.3: Networking
1. Edit Netplan config file: `sudo vi /etc/netplan/50-cloud-init.yaml`<br>
<img width="803" height="315" alt="image" src="https://github.com/user-attachments/assets/2a3fd673-7150-43a7-a49b-10c11ff46e93" /><br>
2. `sudo netplan try` -> `sudo netplan apply`
3. Test connectivity<br>
<img width="770" height="114" alt="image" src="https://github.com/user-attachments/assets/373fa438-6abb-4c0b-8831-0b7d2fd1a111" /><br>

## Step 2: Install nginx and edit Index page
1. `sudo apt update`
2. `sudo apt install nginx`
3. `cd /var/www/html` -> `ls`<br>
<img width="345" height="37" alt="image" src="https://github.com/user-attachments/assets/8337861c-642b-4059-b45a-678567b82c1b" /><br>
4. `sudo nano index.nginx-debian.html`
5. Delete contents
  * **Nano Tip**
    * Go to the beginning of the file and type -> `Alt` + `\`
    * `Ctrl` + `6`
    * Go to the end of the file and type -> `Alt` + `/`
    * Cut all selected text -> `Ctrl` + `k`
6. Replace contents with hostname

## Step 3: Deliverable 1
**Goal:** Nginx:  Screenshot showing the current user's group (id command) and a successful ping from nginx to champlain.edu similar to the one below.  The user should be a member of the sudo group. (Note, this is before your firewall zones are active)
<img width="680" height="152" alt="image" src="https://github.com/user-attachments/assets/5d846945-bbd0-4844-b58b-ba0e2e502861" />

## Step 4: Firewall Port Forwarding (Added after traveler Step 1.3 - **[My Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-06---Port-Forwarding-and-Jump-Boxes#port-forwarding)**)
```
set nat destination rule 10 description "PORT FORWARD HTTP to NGINX"          
set nat destination rule 10 inbound-interface name eth0          
set nat destination rule 10 protocol tcp          
set nat destination rule 10 destination port 80          
set nat destination rule 10 translation address 172.16.50.3          
set nat destination rule 10 translation port 80          
```

***
# Traveler
**Goal:**<br>
  * Network Segment:  SEC350-WAN ✅
  * Configure networking with YOUR IP address ✅
  * Set the Hostname to traveler-yourname ✅
  * Create a named administrative User ✅
  * This is a WAN system, so make sure the default gateway and DNS point to 10.0.17.2. ✅

**[My Tech Journal Entry: Setting Up Road Warrior](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#configuring-rw01)**<br>
**[My Tech Journal Entry: Configuring Windows (WKS01)](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-03---Segmentation#configure-wks01)**

## Step 1: Basic Settings
### Step 1.1: Adjust the Network Adapter Settings
1. traveler should be in the SEC350-WAN network segment

### Step 1.2: Setting Hostname and User information
1. Change Hostname: `settings` -> In the Search bar search for `PC Name` -> `View your PC name` -> `Rename this PC` -> `Restart Now`
2. Add New Local Admin: Search for `lusrmgr.msc` -> `Users` -> Right-Click -> `New User`
3. Created User and Added to Administrator group
4. Change the Champuser admin account password: From lusrmgr -> `Users` -> `champuser` -> `Set Password` -> `Proceed`

### Step 1.3: Networking
1. Configure IP and Network:
  * Click on Network Icon -> `Network and Internet Settings` -> `Ethernet` -> `Network and Sharing Center` -> `Ethernet` -> `Properties` -> Edit IPv4
  * <img width="392" height="416" alt="image" src="https://github.com/user-attachments/assets/2bd66225-3163-4b5f-879c-e541759e1be7" /><br>
2. Successful ping to the gateway and Successful DNS resolution<br>
<img width="618" height="369" alt="image" src="https://github.com/user-attachments/assets/086bd4cd-b9a0-4e7c-97d2-019bf99f6da1" /><br>

3. Successful access of Web server in the DMZ<br> - CAN'T ACCESS YET (Check step 4 of nginx)
<img width="987" height="203" alt="image" src="https://github.com/user-attachments/assets/6aa2c134-81dd-4dd8-9ed4-f6c3667de6cd" />

4. Successful access of Web server through 10.0.17.130<br>
<img width="411" height="169" alt="image" src="https://github.com/user-attachments/assets/1b4c5493-52bb-4eee-b11e-60773a5ffa11" /><br>
**What's behind the link?**<br>
<img width="986" height="638" alt="image" src="https://github.com/user-attachments/assets/31e26929-aed9-4179-8d83-fc55922c5e95" />

## Step 2: Deliverable 2
**Goal:** Screenshot demonstrating port forwarding from your eth0 address on edge01 (10.0.17.XX) to nginx from Traveler similar to the one below.  Also show that your system is named appropriately and that you have a named user.<br>
<img width="837" height="523" alt="image" src="https://github.com/user-attachments/assets/e70abe80-d24c-4e1b-8a3a-0fecb152b5dc" />

***
# nginx wazuh agent
**Goals:**
  * Figure out how to delete the web01 agent from wazuh manager (it is gone and will be replaced by nginx) ✅
  * Install a Wazuh Agent on nginx ✅
  * Run the test shown below. SSH to nginx (from another host) Create a failed login attempt followed by a valid one and elevate to root.  This is shown in the following screenshot. ✅

## Step 1: Delete web01 agent
**[Wazuh Documentation for Deleting Agents](https://documentation.wazuh.com/current/user-manual/agent/agent-management/remove-agents/remove.html)**<br>
1. On wazuh-emma: `sudo /var/ossec/bin/manage_agents`<br>
<img width="395" height="183" alt="image" src="https://github.com/user-attachments/assets/96de5b5e-bc03-4075-8703-14c1d1f8ca2f" /><br>
2. `R` -> To remove an agent
3. Type in the ID for Web01<br>
<img width="551" height="138" alt="image" src="https://github.com/user-attachments/assets/44e2c9b3-ec60-4f96-9e96-643abd00feff" /><br>

## Step 2: Install a wazuh agent on nginx ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-4.1---Wazuh#wazuhossec-agent-on-web01))
### Step 2.1: Get the Installation Command
1. Navigate to 172.16.200.10 on MGMT01
<img width="1080" height="676" alt="image" src="https://github.com/user-attachments/assets/eac34e3c-fde9-4ee6-81a9-b0821a1b22e2" /><br>
2. Navigate to `agents` -> `deploy new agent`
3. <img width="1298" height="675" alt="image" src="https://github.com/user-attachments/assets/723b8452-3ee6-4b2f-9354-de3725dc0787" /><br>
4. Copy the command given

### Step 2.2: SSH into nginx (So we can copy and paste)
1. `ssh emma@172.16.50.3`
2. `curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.11.deb`
3. Follow the commands that wazuh gives you<br>
```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
### Step 2 Success
This initially failed with nginx-emma reading as "never connected", check out troubleshooting
<img width="1089" height="533" alt="image" src="https://github.com/user-attachments/assets/d237f24c-dabd-4d7f-b099-d6844634bb55" />

## Step 3: SSH into Nginx to generate Logs
1. `ssh eviluser@172.16.50.3`
2. Fail password until it denies access
3. Navigate to Wazuh Web Application -> Modules -> Security Events
4. Find Error

### Step 3.1: Deliverable 3
**Goal:** Screenshot on wazuh that shows an invalid ssh user attempting to login to nginx similar to the one above.
<img width="1217" height="713" alt="image" src="https://github.com/user-attachments/assets/f3ed759d-8aca-4dd6-9e7a-c711f0a97635" />

***
# edge01 Zone and Firewalls
**Goals:**
  * Create WAN, DMZ and LAN Zones that default drops and logs, and are assigned to the appropriate interfaces ✅
  * Create the following firewalls and link them to the appropriate zones.  Make sure the default action is drop, and default logging is enabled (this will help you debug).  ✅
  * Make sure the tests described below work:

| Firewall | Requirements | Test |
| :---- | :---- | :---- |
| WAN-TO-DMZ | established allowed backWAN can get to nginx on tcp/80 WAN can get to jump on tcp/22  | ssh from Traveler to jump ✅<br> http from Traveler to nginx ✅ |
| DMZ-TO-WAN | established allowed back<br> nginx can ping any host on the WAN (note, this won't work after firewall is up)  | ping from nginx to champlain.edu  |
| WAN-TO-LAN | established allowed back  | on wks1 browse to a website ✅ |
| LAN-TO-WAN | accept all | on wks1 browse to a website ✅ |
| DMZ-TO-LAN | established allowed back<br> tcp/1514-1515 allowed to wazuh  | show a wazuh log event from nginx and jump on wazuh ✅ |
| LAN-TO-DMZ | established allowed back<br> tcp/80 allowed to nginx<br> tcp/22 allowed to all hosts on DMZ from mgmt01 | from mgmt01 browse to nginx ✅ <br> from mgmt01 ssh into nginx✅<br> from mgmt01 ssh into jump ✅|

## Step 1: Create Zones
```
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'
set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'
set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'
```

## Step 2: Set Default Log and Drop
```
set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name LAN-to-WAN default-action 'drop'
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name WAN-to-DMZ default-action 'drop'
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-WAN default-action 'drop'
set firewall ipv4 name DMZ-to-WAN default-log
set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ default-log
```

## Step 3: LAN-to-WAN
### Step 3.1: Accept all
```
set firewall ipv4 name LAN-to-WAN rule 1 description "ALLOW ALL TRAFFIC FROM LAN to WAN"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
commit
save
```

## Step 4: WAN-to-LAN
### Step 4.1: Established Back Only
```
set firewall ipv4 name WAN-to-LAN rule 1 description "ALLOW ESTABLISHED BACK FROM WAN to LAN"
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established
commit
save
```
### Step 3.2/4.2: Test by Navigating to a Website on WKS01
<img width="999" height="780" alt="image" src="https://github.com/user-attachments/assets/15a90544-0ffa-4a31-a134-531b0ac361f3" />

## Step 5: LAN-to-DMZ
### Step 5.1: established allowed back
```
set firewall ipv4 name LAN-to-DMZ rule 1 description "ALLOW ESTABLISHED BACK FROM LAN to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
commit
save
```

### Step 5.2: tcp/80 allowed to nginx 
```
set firewall ipv4 name LAN-to-DMZ rule 20 description "ALLOW PORT 80 FROM LAN to NGINX"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
```

### Step 5.3: tcp/22 allowed to all hosts on DMZ from mgmt01
```
set firewall ipv4 name LAN-to-DMZ rule 21 description "ALLOW PORT 22 FROM MGMT to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 21 action accept
set firewall ipv4 name LAN-to-DMZ rule 21 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 21 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 21 protocol tcp
```
## Step 6: DMZ-TO-LAN
### Step 6.1: established allowed back
```
set firewall ipv4 name DMZ-to-LAN rule 1 description "ALLOW TRAFFIC BACK FROM DMZ to LAN"
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
commit
save
```

### Step 6.2: tcp/1514-1515 allowed to wazuh
```
set firewall ipv4 name DMZ-to-LAN rule 10 description "ALLOW WAZUH AGENT"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
```

### Step 5.4 / 6.3: Testing
1. **show a wazuh log event from nginx and jump on wazuh**<br>
<img width="1076" height="662" alt="image" src="https://github.com/user-attachments/assets/869b6f22-fcc7-44dc-8098-989d8e6a42be" /><br>
<img width="1072" height="663" alt="image" src="https://github.com/user-attachments/assets/5d039d3d-845d-4ada-8c2e-05b495f5f4ea" /><br>

2. **from mgmt01 browse to nginx**<br>
<img width="560" height="300" alt="image" src="https://github.com/user-attachments/assets/9effab12-1970-4ee7-a958-8a49fa3c88eb" /><br>

3. **from mgmt01 ssh into nginx**<br>
<img width="1091" height="683" alt="image" src="https://github.com/user-attachments/assets/502ee38b-84a9-43e9-b1c8-6e68c8eac9cb" /><br>

4. **from mgmt01 ssh into jump**<br>
<img width="1087" height="741" alt="image" src="https://github.com/user-attachments/assets/1bdde8b9-1cda-4961-8c49-b2b5c898dbb0" /><br>

## Step 7: WAN-to-DMZ
### Step 7.1: established allowed back
```
set firewall ipv4 name WAN-to-DMZ rule 1 description "ALLOW TRAFFIC BACK FROM WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
commit
save
```

### Step 7.2: WAN can get to nginx on tcp/80
```
set firewall ipv4 name WAN-to-DMZ rule 10 description "ALLOW HTTP FROM WAN to NGINX"
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
```

### Step 7.3: WAN can get to jump on tcp/22
```
set firewall ipv4 name WAN-to-DMZ rule 20 description "ALLOW SSH FROM WAN to JUMP"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
```

## Step 8: DMZ-TO-WAN
### Step 8.1: established allowed back
```
set firewall ipv4 name DMZ-to-WAN rule 1 description "ALLOW TRAFFIC BACK FROM DMZ to WAN"
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
commit
save
```

### Step 8.2: nginx can ping any host on the WAN (note, this won't work after firewall is up)
```
set firewall ipv4 name DMZ-to-WAN rule 10 description "ALLOW NGINX TO PING WAN"
set firewall ipv4 name DMZ-to-WAN rule 10 action accept
set firewall ipv4 name DMZ-to-WAN rule 10 destination address 10.0.17.0/24
set firewall ipv4 name DMZ-to-WAN rule 10 protocol icmp
set firewall ipv4 name DMZ-to-WAN rule 10 source address 172.16.50.3
```

### Step 7.4 / 8.3: Testing
1. **ssh from Traveler to jump**<br>
<img width="963" height="373" alt="image" src="https://github.com/user-attachments/assets/a7f1e013-f892-4ebf-80b3-a6d547ef2836" /><br>
2. **http from Traveler to nginx**<br>
<img width="658" height="234" alt="image" src="https://github.com/user-attachments/assets/c71d0e8f-578a-45a9-bcf3-f38ccfca948c" /><br>
3. **ping from nginx to champlain.edu**<br>
I didn't do this before I put my firewall up. Whoops

## Step 9: Deliverable 4: Screenshot from mgmt01 that shows a ssh session to nginx.
<img width="1090" height="732" alt="image" src="https://github.com/user-attachments/assets/2f5bdd6e-e098-4a24-899d-15746c077808" />

***
# DMZ to WAN Drop
## Step 1: Deliverable 5: Provide a screenshot showing a DMZ-to-WAN drop message where the protocol is TCP, DPT=443 and the Destination is the IP presumably associated with champlain.edu
### Step 1.1: Attempt to curl https://champlain.edu from nginx
***
# DHCP
**Goal:** Install a DHCP server on the LAN segment, you can choose your own unused IP in the 172.16.150.0/24 range.  DHCP options should include
  * an IP range of 172.16.150.100-172.16.150.150 ✅
  * a router of 172.16.150.2 ✅
  * a dns server of 172.16.150.2 ✅

**[How to set up an Ubuntu DHCP Server](https://ubuntu.com/server/docs/how-to/networking/install-isc-dhcp-server/)**

## Step 1: Basic Settings
### Step 1.1: Adjust the Network Adapter Settings
1. dhcp should be in the LAN Network Segment

### Step 1.2: Setting Hostname and User information
1. Set Hostname: `sudo hostnamectl set-hostname dhcp-emma`
2. Change DNS: `sudo vi /etc/hosts` -> 127.0.0.1 nginx-emma
3. Change Root Password: `sudo passwd`
4. Add Named User `sudo adduser emma` -> Add to Sudo group `sudo usermod -aG sudo emma`
5. Exit out and log back in

### Step 1.3: Networking
1. Edit Netplan config file: `sudo vi /etc/netplan/50-cloud-init.yaml`<br>
<img width="915" height="324" alt="image" src="https://github.com/user-attachments/assets/18555f34-f177-4063-94ea-cae744437e26" /><br>
2. `sudo netplan try` -> `sudo netplan apply`
3. Test connectivity and DNS Resolution<br>
<img width="721" height="141" alt="image" src="https://github.com/user-attachments/assets/4fe67378-cfbd-4e71-831c-b0988547675a" />

## Step 2: Install DHCP
1. `sudo apt update`
2. `sudo apt install isc-dhcp-server -y`

## Step 3: Configure DHCP
### Step 3.1: Configure the interface it listens on
1. `sudo vi /etc/default/isc-dhcp-server`
2. Change: `INTERFACESv4="ens18"`

### Step 3.2: Configure DHCP Scope
1. `sudo vi /etc/dhcp/dhcpd.conf`
2. Add the following to the configuration file
```
default-lease-time 600;
max-lease-time 7200;
subnet 172.16.150.0 netmask 255.255.255.0 {
    range 172.16.150.100 172.16.150.150;
    option routers 172.16.150.2;
    option domain-name-servers 172.16.150.2;
} 
```
### Step 3.3: Start and Enable DHCP
```
sudo systemctl enable isc-dhcp-server
sudo systemctl start isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

<img width="966" height="186" alt="image" src="https://github.com/user-attachments/assets/8ca0fec6-1190-4c0c-a0d0-f1c386f90926" /><br>

## Step 4: Test on wks01
1. Navigate back to network settings and select "Obtain IP Address Automatically"
2. Run these commands in cmd<br>
```
ipconfig /release
ipconfig /renew
ipconfig /all
```

**Deliverable 6:**<br>
<img width="706" height="688" alt="image" src="https://github.com/user-attachments/assets/edf89fd2-fba7-4d12-9a64-707f5ae44404" />

## Step 5: Install Wazuh Client on dhcp-emma ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-4.1---Wazuh#wazuhossec-agent-on-web01))
### Step 5.1: Get the Installation Command
1. Navigate to 172.16.200.10 on MGMT01
2. Navigate to `agents` -> `deploy new agent`
3. <img width="1298" height="675" alt="image" src="https://github.com/user-attachments/assets/723b8452-3ee6-4b2f-9354-de3725dc0787" /><br>
4. Copy the command given

### Step 2.2: SSH into dhcp-emma (So we can copy and paste)
1. `ssh emma@172.16.150.20`
2. `curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.11.deb`
3. Follow the commands that wazuh gives you<br>
```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
### Step 2 Success
<img width="1068" height="483" alt="image" src="https://github.com/user-attachments/assets/69b97f4d-c7aa-493f-90fe-a707e5631a1a" />

## Step 3: SSH into dhcp-emma to generate Logs
1. `ssh eviluser@172.16.150.20`
2. Fail password until it denies access
3. Navigate to Wazuh Web Application -> Modules -> Security Events
4. Find Error<br>
<img width="1082" height="670" alt="image" src="https://github.com/user-attachments/assets/66a98317-eb6b-4a12-a1b8-9b369e007c5f" />

***
# Traveler -> Jump passwordless ssh
<img width="1005" height="436" alt="image" src="https://github.com/user-attachments/assets/0f11aea6-3da1-4c7a-840e-79f86e06549f" />

***
# Troubleshooting
# Issue 1: Wazuh Agent Not activating
**Information:**
  * Wazuh Agent has been installed on nginx and `systemctl status wazuh-agent` shows that it is running
  * RIP is on and advertising DMZ to LAN (MGMT is on LAN)
  * MGMT01 can access the web server through 172.16.50.3 so it can contact nginx<br>
**Problem:** Wazuh is showing nginx as never activated and it's not logging security events
1. `show ip route` -> Rip is working<br>
<img width="721" height="233" alt="image" src="https://github.com/user-attachments/assets/2cd83a72-fc85-4f68-8d2b-75ce49f87c0c" /><br>
2. Check ossec logs -> `sudo tail -50 /var/ossec/logs/ossec.log`
<img width="1172" height="556" alt="image" src="https://github.com/user-attachments/assets/2637f773-05b6-4de3-8e3d-281f67b7bd03" /><br>
3. Go back and delete duplicate agent -> there was no duplicate agent, I'm just going to restart the installation on nginx
4. Clean Uninstall the Agent
```
sudo systemctl stop wazuh-agent
sudo systemctl disable wazuh-agent
sudo apt remove wazuh-agent -y
sudo apt purge wazuh-agent -y
sudo rm -rf /var/ossec
```
5. Reinstall
6. Did not fix the issue
7. Check ossec logs AGAIN -> `sudo tail -50 /var/ossec/logs/ossec.log`<br>
<img width="1164" height="263" alt="image" src="https://github.com/user-attachments/assets/cc224e11-7e38-471a-873b-fd5ee57eeed3" /><br>
8. `sudo /var/ossec/bin/manage_agents`
9. Delete and refresh key
```
sudo bash -c 'echo "" > /var/ossec/etc/client.keys'
sudo systemctl restart wazuh-agent
```
10. Removed entry from manager again
11. On nginx emma:<br>
```
sudo systemctl stop wazuh-agent
sudo bash -c 'echo "" > /var/ossec/etc/client.keys'
sudo systemctl start wazuh-agent
sudo tail -f /var/ossec/logs/ossec.log
```
12. Try this AGAIN
```
sudo /var/ossec/bin/manage_agents -r 004
sudo systemctl restart wazuh-manager
```
13. DID I REALLY ONLY HAVE TO RESTART IT!!!!!! AHHHHHH<br>
<img width="1089" height="533" alt="image" src="https://github.com/user-attachments/assets/eb5057e7-6766-4e29-a944-c606bb5dceb6" />

# Issue 2: Can't Ssh into Jump from Traveler
1. I'm going to try adding a port forwarding from ssh to jump
```
set nat destination rule 20 description "PORT FORWARD SSH to JUMP"
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
commit
save
```
2. I'm stupid chungus, it's super late, I was doing the wrong IP address (I wasn't using my WAN IP)

# Issue 3: No Error Logs on Edge01
<img width="674" height="34" alt="image" src="https://github.com/user-attachments/assets/c74c23f4-b86e-4409-b82f-7261c38bbb3d" />
