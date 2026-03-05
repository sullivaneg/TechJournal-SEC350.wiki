# Objective
"You will note very quickly that none of your systems record the timezone within the syslog entry.  Without this data, it is challenging to develop a cohesive timeline for events that span multiple log sources and multiple time zones. We are going to fix this."

# Updated Network Diagram
<img width="893" height="689" alt="Screenshot 2026-03-05 at 11 38 04 AM" src="https://github.com/user-attachments/assets/54c36927-809c-4b06-960d-9ed21446156c" />

***
# RW01
1. Comment out a line in syslog.conf file -> `sudo nano /etc/rsyslog.conf`<br>
<img width="579" height="307" alt="image" src="https://github.com/user-attachments/assets/836ec0c3-8b6f-4b7c-a11c-eb768126eea8" /><br>
2. `sudo systemctl restart rsyslog`<br>
3. Test<br>
<img width="579" height="158" alt="image" src="https://github.com/user-attachments/assets/441e0455-f4d9-47c9-b648-41156fc5e636" />

# Apply Changes to Web01 and Log01
## Web01
1. `sudo vi /etc/rsyslog.conf`<br>
<img width="651" height="53" alt="Screenshot 2026-02-18 at 1 18 37 PM" src="https://github.com/user-attachments/assets/f0b555fd-6bf8-4154-9ef2-d85afef6bb27" /><br>
2. Restart rsyslog
3. Test<br>
<img width="655" height="72" alt="image" src="https://github.com/user-attachments/assets/62c3239f-1e17-4db9-9dcd-6005f59b85f4" />

## Log01
1. `sudo vi /etc/rsyslog.conf`<br>
<img width="609" height="132" alt="Screenshot 2026-02-18 at 1 23 43 PM" src="https://github.com/user-attachments/assets/c249fdb0-e294-4dfc-829c-df9e0103062a" /><br>
2. Restart rsyslog
3. Test<br>
<img width="652" height="71" alt="image" src="https://github.com/user-attachments/assets/44f00d85-c538-4784-9981-6ca9ba7340ae" />

# Set up mgmt01
"mgmt01 is an xubuntu system that will be used to simplify remote management, giving you the ability to copy/paste to your internal systems to include VyOS."
1. mgmt01 should be on the LAN
2. Create named admin user and hostname
3. Give IP 172.16.150.10/24 and Default gateway 172.16.150.2

## Set up new NAT Firewall Rules (fw-01
1. NAT Source rule from LAN to WAN
  ```     
  configure     
  set nat source rule 20 description "NAT FROM LAN TO WAN"     
  set nat source rule 20 outbound-interface name eth0     
  set nat source rule 20 source address 172.16.150.0/24     
  set nat source rule 20 translation address masquerade     
  commit     
  save     
  ```     
2. DNS Forwarding Entries
  ```          
  configure     
  set service dns forwarding listen-address 172.16.150.2     
  set service dns forwarding allow-from 172.16.150.0/24     
  commit     
  save     
  ```     
3. Testing dns<br>
<img width="565" height="126" alt="image" src="https://github.com/user-attachments/assets/ba0d7cac-dd14-4701-9e1a-0ff892024b14" /><br>
4. Install Chrome Remote Desktop on MGMT01

# Change username and password on vyos fw01
* Adding a new admin user
  ```     
  configure     
  set system login user emma full-name "Emma"     
  set system login user <username> authentication plaintext-password <password>     
  commit      
  save     
  ```      
* Changing password
  ```     
  configure     
  set system login user vyos authentication plaintext-password <password>     
  commit     
  save     
  ```
  *Repeat for Emma user too*

# Log Organization
1. Undo the work to /etc/rsyslog.conf. Recomment these lines:
 
<img width="808" height="294" alt="image" src="https://github.com/user-attachments/assets/212b09ea-bc40-4765-a599-b235613ff1a1" />

### We're going to curl a custom rsyslog file
1. `cd /etc/rsyslog.d`
2. `sudo dnf update` -> `sudo dnf install wget`
3. `sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`
4. restart rsyslog and test (by sshing into web01)
  * `logger -t I am testing rsyslog from web01`
5. Back on LOG01 - `sudo ls -lR /var/log/remote-syslog/`
6. `cat /var/log/remote-syslog/web01-emma/YYYY.MM.DD.I.log`

# Web01: Logging Authorization Events
We are going to modify the rsyslog client config on Web01 so that authentication events are forwarded to our log server.
1. `sudo vi /etc/rsyslog.d/sec350.conf`<br>
<img width="221" height="39" alt="image" src="https://github.com/user-attachments/assets/907f20f0-f8b7-4e9f-8f9a-5c0c70a7a268" /><br>

## Rw01 -> ssh -> web01
1. ssh into web01 from rw01 -> *Make sure to type in the wrong password at least once*
2. `cat /var/log/remote-syslog/web01-emma/2026.03.03.sshd.log`
<img width="1174" height="136" alt="image" src="https://github.com/user-attachments/assets/0c13ef61-a66f-41e1-8b06-99098eda8f0f" />

# Fw01 Logging Authorization Events
1. in Vyos
```     
conf
set system syslog remote 172.16.50.5 facility authpriv level info    
commit     
save     
```     
2. Exit until you need to login again -> login with the wrong password
3. Login to log01
4. Install tree -> `sudo dnf install tree` -> use tree to view log directory structure<br>
<img width="1174" height="136" alt="image" src="https://github.com/user-attachments/assets/60da4249-3ab5-456b-baab-dc38b8c8a5c7" /><br>
5. Cat the login file<br>

