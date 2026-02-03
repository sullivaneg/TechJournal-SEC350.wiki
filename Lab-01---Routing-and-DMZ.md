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




