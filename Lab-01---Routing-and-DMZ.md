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
# Network Diagram
<img width="795" height="648" alt="networkdiagram" src="https://github.com/user-attachments/assets/59bf1409-2e9b-4d1c-a103-c8c488f61e83" />

***

# Configuring rw01
rw01 is a Linux system based upon Ubuntu (xubuntu) that will be used to test your firewall defenses. 

## Configuring WAN, IP, Sudo User, Hostname
1. Check that rw01 on WAN<br>
<img width="599" height="152" alt="image" src="https://github.com/user-attachments/assets/4b8d3bca-3283-41e0-8474-88befcab8ec8" /><br>
2. Change champuser default password, create new sudouser, change hostname (```sudo hostnamectl set-hostname rw01-emma```)
3. Check that IP matches network assignment<br> -> ```nmtui```<br>
<img width="504" height="198" alt="image" src="https://github.com/user-attachments/assets/5ff0ddb7-e40e-42ad-af2c-8f97bba95222" /><br>
<img width="563" height="241" alt="image" src="https://github.com/user-attachments/assets/c7341624-4c96-45e4-a5e3-4f0b7e058157" /><br>
4.  Test connection to default gateway<br>
<img width="452" height="112" alt="image" src="https://github.com/user-attachments/assets/726cc74d-5eaf-4f92-80ae-cfddbe2ecc51" /><br>
5. ```systemctl restart NetworkManager```

***
# Configuring Routing on fw01
We're configuring routing using vyOS on fw01. 

## Adjust the network adapter settings<br>
  * net0 = WAN
  * net1 = DMZ
  * net2 = LAN<br>
<img width="557" height="83" alt="image" src="https://github.com/user-attachments/assets/b56de527-8a15-4228-93bc-9c6491b7628a" /><br>

## Setting the Hostname
* ```configure```
* ```set system host-name fw01-emma```
* ```commit``` -> ```save``` -> ```exit```

## Interface Assignment
### Configuring Descriptions
1. ```show interfaces```
2. WAN Assignment -> eth0
  * ```configure```
  * ```set interfaces ethernet eth0 description SEC350-WAN```
  * ```commit``` -> ```save``` -> ```exit```
3. DMZ Assignment -> eth1
  * ```configure```
  * ```set interfaces ethernet eth1 description SEC350-DMZ```
  * ```commit``` -> ```save``` -> ```exit```
4. LAN Assignment -> eth2
  * ```configure```
  * ```set interfaces ethernet eth2 description SEC350-LAN```
  * ```commit``` -> ```save``` -> ```exit```<br>
<img width="722" height="166" alt="image" src="https://github.com/user-attachments/assets/88be4727-4c08-448c-850a-145c2288d351" />

### Configuring interface addresses
1. ```configure```
2. ```set interfaces ethernet eth0 address 10.0.17.130/24```
3. ```set interfaces ethernet eth1 address 172.16.50.2/29```
4. ```set interfaces ethernet eth2 address 172.16.150.2/24```<br>
<img width="724" height="198" alt="image" src="https://github.com/user-attachments/assets/ee3c99ea-a939-4cf4-993a-cdc18fbb2391" />

## Gateway and DNS
1. ```configure```
2. ```set protocols static route 0.0.0.0/0 next-hop 10.0.17.2```
3. ```set system name-server 10.0.17.2```
4. ```commit``` -> ```save``` -> ```exit```<br>
***
# Configuring web01
Web01 is a Rocky Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29. 
1. Ensure web01’s network adapter is on the SEC350-DMZ Network.<br>
<img width="601" height="201" alt="image" src="https://github.com/user-attachments/assets/009c158c-16b7-4810-8f2c-f9e870e78700" />
<br>
2. ```nmtui```<br>
<img width="600" height="251" alt="image" src="https://github.com/user-attachments/assets/0c2d8bd5-16e6-4a8c-84ac-6bf9510a1ab0" /><br>
3. ```sudo restart NetworkManager```
4. ```sudo nmtui```<br>
<img width="432" height="122" alt="image" src="https://github.com/user-attachments/assets/bcec7943-c4ed-4621-8059-0b768959c123" /><br>
5. Test connectivity<br>
<img width="533" height="115" alt="image" src="https://github.com/user-attachments/assets/e730df09-539d-4129-960b-9231f7fccc36" /><br>
6. Add user (```useradd emma```), change password (```passwd``` & ```passwd emma```), add to wheel group (```usermod -aG wheel emma```, confirm (```groups emma```), exit and sign in as named user

***
# Configuring fw01 for NAT and DNS Forwarding on fw01
## NAT
1. ```configure``` -> ```set nat source rule 10 description "NAT FROM DMZ to WAN"```
2. ```set nat source rule 10 outbound-interface name eth0```
3. ```set nat source rule 10 source address 172.16.50.0/29```
4. ```set nat source rule 10 translation address masquerade```
5. ```commit``` -> ```save```
6. Confirm that you can ping ip addresses but not hostnames from web01<br>
<img width="540" height="178" alt="image" src="https://github.com/user-attachments/assets/642dd133-d6d8-42f7-ba5a-1c4e8e1d5d8a" /><br>

## DNS Forwarding
1. ```set service dns forwarding listen-address 172.16.50.2```
2. ```set service dns forwarding allow-from 172.16.50.0/29```
3. ```set service dns forwarding system```
4. ```commit``` -> ```save```

***
# Configuring log01
Log01 is starting on DMZ but then it will move to its own network
## Set IP, hostname, user, change passwd
1. ```nmtui```<br>
<img width="602" height="254" alt="image" src="https://github.com/user-attachments/assets/54aa0ff7-2a51-4118-b561-eecd647171de" /><br>
2. Change hostname<br>
<img width="424" height="115" alt="image" src="https://github.com/user-attachments/assets/c1c5c4f3-44eb-4572-8f1d-5a594703cecd" /><br>
3. Add user (```useradd emma```), change password (```passwd``` & ```passwd emma```), add to wheel group (```usermod -aG wheel emma```, confirm (```groups emma```), exit and sign in as named user
4. Check if you can ping by hostname:<br>
<img width="842" height="368" alt="image" src="https://github.com/user-attachments/assets/babeaa0e-c011-4f3a-8ee3-0d6a8172c261" /><br>

***
# Configuring httpd on web01
## Installing httpd
1. ```sudo dnf update```
2. ```sudo dnf install httpd```
3. ```sudo systemctl start httpd```
4. ```sudo systemctl enable httpd```
5. ```sudo systemctl status httpd```

## Configuring firewall to allow http, https
1. ```sudo firewall-cmd --permanent --add-service=http```
2. ```sudo firewall-cmd --permanent --add-service=https```
3. ```sudo firewall-cmd --reload```

## Testing httpd on web01 from rw01
rw01's default gateway is 10.0.17.2, we need to tell it that any address in your DMZ should route via your firewall’s WAN interface.  We do this with a static route on rw01.
1. add static route -> ```sudo ip route add 172.16.50.0/29 via 10.0.17.130```
2. Check connectivity<br>
<img width="441" height="107" alt="image" src="https://github.com/user-attachments/assets/e03d83d8-3fa4-447a-be2e-c3da5beb5084" /><br>
3. Browse to test page<br>

***
# Configuring rsyslog services on log01
log01 will be receiving syslog traffic from fw01 and web01. 
1. Allow UDP and TCP 514 for syslog traffic permanently.
  * ```sudo firewall-cmd --permanent --add-port=514/tcp```
  * ```sudo firewall-cmd --permanent --add-port=514/udp``
  * ```sudo firewall-cmd --reload```
2. Check for syslog -> ```sudo systemctl status rsyslog```<br>
<img width="1206" height="279" alt="image" src="https://github.com/user-attachments/assets/fcad9c8e-012d-4a0c-be26-06b24c0a1b28" /><br>
3. On log01, the /etc/rsyslog.conf file needs to be modified to receive syslog messages over ports 514 tcp and udp.  Uncomment the appropriate lines (see below) and restart the rsyslog service
  * Uncomment tcp/udp reception input and module<br>
  <img width="572" height="164" alt="image" src="https://github.com/user-attachments/assets/32b2e053-fd29-4cc6-95c5-bf1dbe366abc" /><br>
  * ```sudo systemctl restart rsyslog```
  * Check<br>
  <img width="722" height="118" alt="image" src="https://github.com/user-attachments/assets/73c21796-fa37-4fe1-9868-d978ca902834" /><br>

***
# Configuring rsyslog client on web01
1. Check for rsyslog -> ```sudo systemctl status rsyslog```
2. ```sudo vi /etc/rsyslog.d/sec350.conf```<br>
<img width="268" height="72" alt="image" src="https://github.com/user-attachments/assets/e5cb385e-513e-49f9-b666-42534a0c7e17" /><br>
3. ```sudo systemctl restart rsyslog```

## Test rsyslog messaging from web01 to log01
1. On log01, tail -f the /var/log/messages file<br>
<img width="1282" height="230" alt="image" src="https://github.com/user-attachments/assets/cec38ef1-c56f-479d-ba5f-0ed27e66ac9d" /><br>
2. On web01 use logger to send a syslog message<br> -> ```logger -t test TESTFROMWEB01TOLOG01```
3. Check log01's /var/log/messages<br>
<img width="1286" height="237" alt="image" src="https://github.com/user-attachments/assets/4c112447-c9e2-4f3b-8379-65acad898a7a" /><br>

***
# rw01 -> SSH -> web01 -> SSH -> log01
From rw01, use a SSH session to login to web01, from that SSH session login to log01.<br>

***
# vyOS Commands
* Configuration
  * ```config``` -> Enters configuration mode
  * ```commit``` -> Applies changes
  * ```save``` -> Saves changes
* Set Hostname -> ```set system host-name <hostname>```
* Set Interfaces -> ```set interfaces ethernet ethX description <description>```
* Set Interfaces IP Address -> ```set interfaces ethernet ethX address <ip address>/<cidr>```
* Set Gateway -> ```set protocols static route 0.0.0.0/0 next-hop <gateway address>```
* Set DNS -> ```set system name-server <ns ip address>```
* Set NAT 
  * ```set nat source rule <rule #> description <description>```
  * ```set nat source rule <rule #> outbound-interface name ethX```
  * ```set nat source rule <rule #> source address <ip address>/<cidr>```
  * ```set nat source rule <rule #> translation address masquerade```
* Set DNS forwarding
  * ```set service dns forwarding listen-address <ip addr>```
  * ```set service dns forwarding allow-from <ip address>/<cidr>```
  * ```set service dns forwarding system```

***







