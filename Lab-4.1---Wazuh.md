# Objective
"we are going to experiment with a far more modern logging system called [Wazuh](https://documentation.wazuh.com/).  We are using this because of the relative ease of installation + functionality.  Unlike a traditional syslog client and server, Wazuh allows us to install agents on supported systems. Agents can refine information sent to their SIEM for streamlined analysis."<br>
<img width="543" height="585" alt="image" src="https://github.com/user-attachments/assets/86087dd0-3903-4f2e-86d2-e41afd894c42" />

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
# Wazuh Installation
1. On wazuh-emma, for a single node installation: `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`
2. Make note of the admin password that is given at the end when it tells you you can access the web interface.
3. Log in to wazuh from mgmt01<br>
<img width="1043" height="697" alt="image" src="https://github.com/user-attachments/assets/1a79c4b7-ccc1-4c67-b885-bfae328ac30a" />

# Wazuh/OSSEC Agent on web01
1. Find the groups screen in Wazuh -> add a new group called `linux`<br> (`management` -> `groups` -> `add new group` -> name `linux`)
<img width="684" height="415" alt="image" src="https://github.com/user-attachments/assets/b21b9aa7-11ec-49b5-9010-526a2370f8b6" />
2. Find the agents screen<br>
<img width="604" height="418" alt="image" src="https://github.com/user-attachments/assets/4bb9eb50-27cd-46c7-b349-60e059fda492" /><br>
3. Create an agent with the following configuration<br>
<img width="1034" height="626" alt="image" src="https://github.com/user-attachments/assets/fbb57c93-c26c-4c6e-9c21-985e1673cd62" /><br>
  * Add agent to the linux group

## Web 01
Adding an agent gives us a command that we can run on web01-emma.
1. Install chkconfig on web01 and run the commands provided by Wazuh -> `sudo yum install chkconfig`<br>
  ```    
  sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm     
  ```     
2. Use the systemctl commands provided by wazuh to start the agent<br>
  ```      
  sudo systemctl daemon-reload        
  sudo systemctl enable wazuh-agent
  sudo systemctl start wazuh-agent      
  ```      
<img width="887" height="234" alt="image" src="https://github.com/user-attachments/assets/7a69abdb-f268-4a79-9ccc-b6a993079846" /><br>

***
# Wazuh Research
[Documentation](https://documentation.wazuh.com/current/index.html)
[Wazuh Agent User Manual](https://documentation.wazuh.com/current/user-manual/agent/index.html)

### Installation Steps
See "Wazuh Installation" section above.

### Agent Installation
See "Wazuh/OSSEC Agent on web01" section above.

### Agent Files storage 
Agent files are stored in /var/ossec on the agent machine. To access the directory you must signed into the root user (or sudo up from an admin user).

#### Directory Structure
<img width="893" height="788" alt="image" src="https://github.com/user-attachments/assets/716cad79-444d-4975-bf5c-a14d1999a72a" /><br>
<img width="1112" height="792" alt="image" src="https://github.com/user-attachments/assets/886af8b5-7dcb-41c7-a9a9-a6c2b4279b6c" /><br>
<img width="1031" height="789" alt="image" src="https://github.com/user-attachments/assets/15752dee-e743-455a-86cb-fbcc816b14c9" /><br>