# Objective
In this lab, we are going to segment our network by adding a new firewall and a new network (MGMT). We will retire our log01 server in a few days, and replace it now with a new server on the MGMT network.<br>
<img width="617" height="621" alt="image" src="https://github.com/user-attachments/assets/1872e713-0f15-46ea-b3d4-526a9b6ec3e9" />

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
<img width="681" height="835" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/e0e1f74b-1bc3-41a2-ab20-26ac2fa5d262" />

***
# Configure WKS01
1. Add WKS01 to the LAN
2. Change Hostname: `settings` -> In the Search bar search for `PC Name` -> `Rename this PC` -> `Restart Now`
3. Add New Local Admin: Search for `lusrmgr.msc` -> `Users` -> Right-Click -> `New User`
4. Created User and Added to Administrator group
5. Change the Champuser admin account password: From lusrmgr -> `Users` -> `champuser` -> `Set Password` -> `Proceed`
6. Configure IP and Network:
  * Click on Network Icon -> `Network and Internet Settings` -> `Ethernet` -> `Network and Sharing Center` -> `Ethernet` -> `Properties` -> Edit IPv4
  * <img width="392" height="367" alt="image" src="https://github.com/user-attachments/assets/e27cfcb9-0db9-4e2f-ad37-cd94ddf6abae" />
7. Successful ping to the gateway<br>
<img width="473" height="203" alt="image" src="https://github.com/user-attachments/assets/51c97ab8-2f94-43cb-b2aa-409826c3bf44" /><br>
8. Successful DNS resolution<br>
<img width="491" height="207" alt="image" src="https://github.com/user-attachments/assets/5125c342-087c-4274-bb1b-05355a29572a" /><br>
9. Successful access of Web server in the DMZ<br>
<img width="862" height="412" alt="image" src="https://github.com/user-attachments/assets/033f9763-e36f-40d0-a457-4a725c17c2d6" /><br>

# Update fw01-emma with LAN configuration
> * In week 1 we created a NAT source rule 10 for the DMZ. 
> * In week 2, we created a new NAT source rule 20 for the LAN.  
> * In this part, we are going to create a source rule 30 for NAT FROM MGMT to WAN ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-02---Timezones-&-Logging#set-up-new-nat-firewall-rules-fw-01))
1. Nat Source Rule from MGMT to WAN<br>
  ```     
  configure     
  set nat source rule 30 description "NAT FROM MGMT TO WAN"     
  set nat source rule 30 outbound-interface name eth0     
  set nat source rule 30 source address 172.16.200.0/28     
  set nat source rule 30 translation address masquerade     
  commit     
  save     
  ```    
# Configure fw-mgmt
The Management Firewall is going to separate the main LAN production network from the systems used by administrators to manage this network (MGMT).<br>
<img width="957" height="328" alt="image" src="https://github.com/user-attachments/assets/5bf8c0ea-fad7-4f86-910f-e3e7d601829e" />
1. Set Hostname<br>
  ```    
  configure    
  set system host-name fw-mgmt-emma    
  commit     
  save     
  exit    
  exit    
  ```     
2. Change Default Password and add a new named admin user ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-02---Timezones-&-Logging#change-username-and-password-on-vyos-fw01))
3. Set interface descriptions ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#interface-assignment)<br>
  ```     
  set interfaces ethernet eth0 description "EMMA-LAN"      
  set interfaces ethernet eth1 description "EMMA-MGMT"
  commit     
  save     
  ```
4. Set interface addresses ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#configuring-interface-addresses))<br>
  ```    
  set interfaces ethernet eth0 address 172.16.150.3/24      
  set interfaces ethernet eth1 address 172.16.200.2/28
  ```      
5. `commit` -> `save` -> `exit` -> `show interfaces`<br>
<img width="719" height="179" alt="image" src="https://github.com/user-attachments/assets/50a5caec-5e9e-48e1-80b4-6234b7104f37" /><br>
6. Gateway and DNS ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#gateway-and-dns))<br>
  ```     
  configure    
  set protocols static route 0.0.0.0/0 next-hop 172.16.150.2     
  set system name-server 172.16.150.2    
  ```
7. DNS Forwarding ([Tech Journal Entry](https://github.com/sullivaneg/TechJournal-SEC350/wiki/Lab-01---Routing-and-DMZ#dns-forwarding))<br>
  ```      
  set service dns forwarding listen-address 172.16.200.2      
  set service dns forwarding allow-from 172.16.200.0/28      
  set service dns forwarding system     
  ```   

# Configure mgmt02 
1. It's in the MGMT Subnet
2. Change System Hostname to mgmt02-emma (Refer to WKS01 Setup above)
3. New Local Named Admin (Refer to WKS01 Setup above)
4. Administrator Account default password was changed at initial login
5. Configure IP (Refer to WKS01 Setup above)<br>
  * <img width="400" height="367" alt="image" src="https://github.com/user-attachments/assets/681f3a91-6613-4e47-a9f8-97247f2b4cf5" /><br>
6. Successful ping to the gate<br>
<img width="471" height="204" alt="image" src="https://github.com/user-attachments/assets/ebf15c72-d909-4be2-af7f-8d6f4e25b607" /><br>

# RIP on fw01 and fw-mgmt
"We are going to configure fw1 and fw-mgmt in such a way that they know of each other's attached networks.  This should be a refresher from NET150 and NET215, however we will be using Vyos and not packet tracer."
## fw01 - enable RIP on eth2(LAN) and advertise the DMZ Network
  ```    
  configure
  set protocols rip interface eth2    
  #share routes to the DMZ    
  set protocols rip network 172.16.50.0/29      
  commit    
  save     
  ```
     
## fw-mgmt - Enable RIP on eth0(LAN) and advertise the MGMT network
  ```     
  set protocols rip interface eth0     
  #share routes to the management network     
  set protocols rip network '172.16.200.0/28'    
  commit    
  save   
  ```   

***
# Bye Bye Log01
***

# Configure Server Wazuh
"Wazuh is a new ubuntu server. Configure it on the SEC350-MGMT network with the following address information. It may take some time to boot because it's looking for a non-existent dhcp server."

1. Add to MGMT Network device/subnet
2. Basic Setup
  * Change password for default user: `passwd`
  * Add new named admin user: `sudo adduser emma` -> `sudo usermod -aG sudo emma` -> Log out and back in
  * Change Hostname: `sudo hostnamectl set-hostname wazuh-emma`
  * `sudo vi /etc/hosts`<br>
      <img width="495" height="163" alt="image" src="https://github.com/user-attachments/assets/2374e964-06ac-4476-b5a4-6b30fb8b2028" /><br>
3. Configure IP using Netplan -> `sudo vi /etc/netplan/50-cloud-init.yaml`<br>
<img width="696" height="310" alt="image" src="https://github.com/user-attachments/assets/8f4f48d2-9cc1-4224-aabd-9be7a57f8e1f" /><br>
4. `sudo netplan try` -> `sudo netplan apply`
5. Test<br>
<img width="735" height="386" alt="image" src="https://github.com/user-attachments/assets/271b9845-a62b-4a4d-aecb-aac2cb0d0116" /><br>

# Update Client Logging Configurations
1. On web01, remove your rsyslog dropin configuration from /etc/rsyslog.d -> `sudo rm /etc/rsyslog.d/sec350.conf`
2. On fw1, delete syslog host 172.16.50.5 setting from configuration<br>
  ```     
  configure    
  delete system syslog remote 172.16.50.5     
  commit     
  save      
  ```

***
# Exporting Firewall Configuration
Thanks to Rune for helping me with this part.

## fw01
1. `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/fw01-config-1.txt`
2. `configure` -> `set service ssh` -> `commit` -> `save`
3. **After Done** -> `delete service ssh`

## fw-mgmt
1. `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/fw-mgmt-config-1.txt`
2. `configure` -> `set service ssh` -> `commit` -> `save`
3. **After Done** -> `delete service ssh`

## mgmt01
1. `scp emma@172.16.150.2:/config/fw01-config-1.txt`
2. `ssh-keygen -t rsa -b 4096`
3. `eval "$(ssh-agent -s)"` -> `ssh-add /home/Emma/.ssh/id_rsa`
4. `cat /home/rmma/.ssh/id_rsa.pub` -> Copy and Paste In Github: `Settings` -> `SSH and GPG keys` -> `New SSH key` -> `Authentication key`
5. `ssh -T git@github.com`
6. `apt-get install git` -> `git clone <repo url>`
7. `mkdir SEC350/fw-config` -> `cp fw01-config-1.txt SEC350/firewall-config`
8. `git config --global user.email "your.email@gmail.com"`
9. `git config --global user.name "name"`
10. `git add` -> `git commit -m <message>` -> `git push`

## mgmt02
1. `scp emma@172.16.200.2:/config/fw-mgmt-config-1.txt`
2. `scp C:\Users\emma\fw-mgmt-config-1.txt emma@172.16.150.10:/home/Emma`

## mgmt01
1. `cp fw-mgmt-config-1.txt SEC350/firewall-config` 
2. `git add` -> `git commit -m <message>` -> `git push`
