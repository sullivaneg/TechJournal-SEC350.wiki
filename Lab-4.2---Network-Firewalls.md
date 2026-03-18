# Objective
In this lab we are going to manage traffic between the LAN, DMZ, WAN and MGMT networks by implementing Firewall functionality.

# Current Infrastructure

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
# Prerequisites
## rw01 can ping web01 via its static route, rw01 can browse to web01
<img width="1042" height="774" alt="image" src="https://github.com/user-attachments/assets/df8d4b46-5505-4f61-b9cf-5db4be76f8b6" />

## wks01 can browse web01
<img width="976" height="525" alt="image" src="https://github.com/user-attachments/assets/b35ee167-e96e-4c7b-85e1-599cd75c983c" />

## wks01 can browse wazuh
<img width="1029" height="522" alt="image" src="https://github.com/user-attachments/assets/f6e6dcd2-9033-46df-83f0-5187255052f7" />

## wks01 can ping wazuh
<img width="751" height="359" alt="image" src="https://github.com/user-attachments/assets/a97f22fb-0cdb-498e-b65e-ac8ead83b70c" />

***
# Task 1: Configuring fw01
Create and link firewall zones to interfaces (eth0, eth1, eth2)
  ```      
  set firewall zone WAN     
  set firewall zone DMZ     
  set firewall zone LAN     
  set firewall zone WAN member interface eth0      
  set firewall zone DMZ member interface eth1     
  set firewall zone LAN member interface eth2     
  commit save     
  ```      

# Task 2: Creating default drop and log rules across fw01
## Part 1: WAN and DMZ firewalls
We are going to creat firewalls for WAN to DMZ and DMZ to WAN, we are going to lock them down with a default drop directive, and we will log violations of the firewall rules.  We will also assign firewalls to the respective direction of communication between zones.

### Firewalls for WAN and DMZ
```    
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log
```

### Assigning Firewalls to Zones
```
set firewall zone WAN from DMZ firewall name DMZ-to-WAN 
set firewall zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```

* Attempting to connect to web01 from rw01 should fail
<img width="475" height="86" alt="image" src="https://github.com/user-attachments/assets/7c66d5ba-31dd-45e3-af14-ff2d76f3fb53" /><br>
* On fw01, monitor the firewall logs -> `tail -f /var/log/messages.1 | grep WAN`<br>
<img width="722" height="169" alt="image" src="https://github.com/user-attachments/assets/8b447d8c-9b15-4154-8f60-5c9c99450e04" /><br>
 
## Part 2: Allow HTTP inbound
Allow http traffic from the WAN to the DMZ based web01 using the following syntax, remember you use your IP address for web01.<br>
```
set firewall ipv4 name WAN-to-DMZ rule 10 description "ALLOW HTTP from WAN to WEB01"
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
```    
<img width="719" height="203" alt="image" src="https://github.com/user-attachments/assets/69d3ec2b-f459-4ad0-9b0f-54f0cd86226c" /><br>
    
* **Test**<br> (It should still fail, because this time the failure is due to another firewall.  The communication was stopped on the way back out, not on the way in.  We need to explicitly tell the DMZ-TO-WAN firewall to allow established connections initiated from the WAN back out again.)<br>
<img width="334" height="49" alt="image" src="https://github.com/user-attachments/assets/bdfaddf9-5165-4306-90b3-0e865e2c2856" />
1. The rule is DMZ-to-WAN or outbound traffic from the DMZ back to rw01
2. The source ip is web01
3. The source port is port 80/tcp (the web server response to the wget from rw01)

## Step 3: Allowing established connections back out again
```
set firewall ipv4 name DMZ-to-WAN rule 1 description "ALLOW PACKETS BACK from DMZ to WAN"
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established    
```      
<img width="721" height="169" alt="image" src="https://github.com/user-attachments/assets/77fe0870-97ea-467c-9918-df50ebe29c93" /><br>

### Try Wget again
* Change index page for web server
  * cd /etc/httpd/conf.d/
  * sudo rm welcome.conf
  * cd /var/www/html
  * nano index.html<br>
* Access<br>
<img width="993" height="351" alt="image" src="https://github.com/user-attachments/assets/603a35c0-7fdf-4484-94ea-871e12730101" />

## Step 4: DMZ and LAN Traffic Firewalls
We are going to continue our firewalling by creating default firewalls for LAN and DMZ and link them to zone policies.

### Firewalls
```
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name DMZ-to-LAN default-log 
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name LAN-to-DMZ default-log
```

### Zones
```
set firewall zone LAN from DMZ firewall name DMZ-to-LAN 
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
```

## Step 5: Wassup with Wazuh
"Right now we have firewalls whose only rules are to drop everything (except port 80 to web01 from the WAN).  We are now going to use debugging techniques shown earlier to find out why our Wazuh traffic doesn’t work between DMZ and LAN (actually MGMT, but fw01 does not know about the MGMT network, just the LAN).

The Wazuh server expects clients to connect to it via tcp/1514 and tcp/1515, this is a good connection to start with.  We will examine our logs to see if there are any drop messages for these ports."

### DMZ-To-LAN
<img width="723" height="198" alt="image" src="https://github.com/user-attachments/assets/22696b96-6d11-408c-8e3d-54fa4dbf5410" />

## Step 6: Allow Wazuh agent Communications
* goal is to allow ports 1514 and 1515 through the DMZ-to-LAN firewall<br>]
```
set firewall ipv4 name DMZ-to-LAN rule 10 description "ALLOW WAZUH AGENT CONNECTION"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
```

## Step 7: Allowing Established Wazuh Traffic Back
* Create a new rule that allows established connections back through LAN-to-DMZ
```
set firewall ipv4 name LAN-to-DMZ rule 1 description "ALLOW PACKETS BACK FROM WAZUH to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
```

## Step 8: Configure LAN-to-WAN Firewall
"We are receiving complaints from our Burlington-based employees because they cannot surf the internet or listen to Spotify.  It is also likely that CRD is no longer working.  We need to allow clients to initiate any connections to the WAN.  This one requirement can be the [Achilles Heel](https://en.wikipedia.org/wiki/Achilles%27_heel) of network security.  Clients in this zone typically need to initiate connections in a very permissive manner to do their jobs.  We may need to look at supplementary host based controls and restrictive web proxies later.

Create a default LAN to WAN firewall and associate it with the appropriate zone policy.  This firewall will have only one rule allowing LAN clients to initiate WAN connections."

```
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log 
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall ipv4 name LAN-to-WAN rule 1 description "ALLOW TRAFFIC FROM LAN to WAN"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
```

# Step 9: Configure WAN-to-LAN Firewall
Create the WAN-TO-LAN firewall, link it to the appropriate zones and allow established connections back from WAN to LAN.<br>
```
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log 
set firewall zone LAN from WAN firewall name WAN-to-LAN
set firewall ipv4 name WAN-to-LAN rule 1 description "ALLOW TRAFFIC FROM WAN to LAN"
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established
```

# Step 10: Configure LAN to DMZ Firewall 
"As communication between LAN and DMZ is currently broken, we need to create a firewall, assign to the appropriate zone policy and adjust it to only allow the traffic we want to go through.  We want wks01 to be able to browse to web01 and we want mgmt01 to ssh into anything on the DMZ.

With that in mind, create firewall rules on LAN-TO-DMZ that allows 
* 80/tcp from LAN to web01.
* 22/tcp from mgmt01 to the DMZ

* We already configured LAN-to-DMZ to have default drop and log in Step 4, as well as assigned it to a zone. 
```
configure

# Rule 20: Allow HTTP from LAN to web01
set firewall ipv4 name LAN-to-DMZ rule 20 description "ALLOW PORT 80 FROM LAN to WEB01"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp

# Rule 21: Allow SSH from mgmt01 to DMZ
set firewall ipv4 name LAN-to-DMZ rule 21 description "ALLOW PORT 22 FROM MGMT01 to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 21 action accept
set firewall ipv4 name LAN-to-DMZ rule 21 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 21 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 21 protocol tcp

commit
save
```

<img width="723" height="249" alt="image" src="https://github.com/user-attachments/assets/ebc69622-7bed-45b7-84f3-bc603a7db300" />

## Step 11: DMZ to LAN Firewall
```
set firewall ipv4 name DMZ-to-LAN rule 1 description "ALLOW TRAFFIC BACK FROM DMZ to LAN"
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
```

***
# Task 2: Configuring fw-mgmt
## Create LAN and MGMT zones on fw-mgmt
### Create Zones and Assign Interfaces
```
configure

set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
```

### LAN-to-MGMT
Create a LAN-to-MGMT firewall that:
* Allows 1514,1515/tcp from LAN to wazuh
* Allows 443/tcp from mgmt01 on LAN to wazuh
* Allows 22/tcp from mgmt01 on LAN to wazuh
* Allows established traffic back through the related firewall

1. Create the firewall and set zone
```
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
```

2. Rule 1: Allow Established traffic back
```
set firewall ipv4 name LAN-to-MGMT rule 1 description "ALLOW TRAFFIC BACK FROM LAN to MGMT"
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
```

3. Rule 10: Allow Wazuh agent ports from LAN
```
set firewall ipv4 name LAN-to-MGMT rule 10 description "ALLOW 1514,1515/tcp FROM LAN to WAZUH"
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
```

4. Rule 20: Allow 443 from mgmt01 to wazuh
```
set firewall ipv4 name LAN-to-MGMT rule 20 description "ALLOW PORT 443 FROM MGMT01 to WAZUH"
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
```

5. Rule 30: Allow 22 from mgmt01 to wazuh
```
set firewall ipv4 name LAN-to-MGMT rule 30 description "ALLOW PORT 22 FROM MGMT01 to WAZUH"
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
```

### MGMT-to-LAN
Create a MGMT-TO-LAN firewall that:
* Allows MGMT to initiate any connection to the LAN
* Allows MGMT to initiate any connection to the DMZ
* Allows established traffic back again
If you do this right, you should be able to connect from mgmt02 to the DMZ like so.
1. wget to web01
2. ping to mgmt01
3. ping outside will fail because you didn't explicitly allow MGMT to go anywhere but LAN and DMZ.

1. Create the firewall and set zone
```
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
```

2. Rule 1: Allow established traffic back
```
set firewall ipv4 name MGMT-to-LAN rule 1 description "ALLOW ESTABLISHED TRAFFIC BACK"
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
```

3. Rule 10: Allow MGMT to initiate any connection to LAN
```
set firewall ipv4 name MGMT-to-LAN rule 10 description "ALLOW MGMT to LAN ALL CONNECTIONS"
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
```

4. Rule 20: Allow MGMT to initiate any connection to DMZ
```
set firewall ipv4 name MGMT-to-LAN rule 20 description "ALLOW MGMT to DMZ ALL CONNECTIONS"
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall ipv4 name MGMT-to-LAN rule 20 destination address 172.16.50.0/29
```

