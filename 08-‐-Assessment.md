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
  * Set your Hostname to edge01-your name ✅
  * Configure gateway, dns and all three ip addresses ✅
  * Set NAT source rules so that DMZ and LAN hosts are masqueraded by the WAN interface, don't forget to include the MGMT source network ✅
  * Forward DNS requests from DMZ and LAN interfaces and their networks. ✅ Don't forget to also accept MGMT traffic. ✅
  * on edge01 Add RIP, advertising the DMZ Network ✅ (you may need to restart fw-mgmt for this relationship to work)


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

*** 
# nginx
**Goals:**<br>
  * Network Segment:  SEC350-DMZ ✅
  * Set your hostname to nginx-yourname ✅
  * Configure networking ✅
  * Create a sudo user with your name ✅
  * Install and enable nginx, delete the default welcome page, create an index page with your hostname as its content ✅

**[My Tech Journal Entry: Configuring Web01](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#configuring-web01)**<br>
**[My Tech Journal Entry: Jump Box and Netplan](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#configure-the-jump-box)**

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

***
# Traveler
**Goal:**<br>
  * Network Segment:  SEC350-WAN
  * Configure networking with YOUR IP address
  * Set the Hostname to Traveler-yourname
  * Create a named administrative User
  * This is a WAN system, so make sure the default gateway and DNS point to 10.0.17.2. 

**[My Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#configuring-rw01)**

## Step 1: Basic Settings
### Step 1.1: Adjust the Network Adapter Settings
1. traveler should be in the SEC350-WAN network segment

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

