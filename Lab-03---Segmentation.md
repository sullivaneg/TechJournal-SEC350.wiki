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
<img width="1536" height="648" alt="image" src="https://github.com/user-attachments/assets/a786daf2-885f-4aa3-ae2a-c419bd82324b" />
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

#