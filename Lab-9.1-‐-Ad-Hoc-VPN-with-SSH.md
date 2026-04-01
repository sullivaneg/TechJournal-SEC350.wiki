# Objective
SSH allows you to create a remote port forwarding tunnel such that connections to a local port on say traveler will traverse an ssh tunnel from traveler to jump and then be forwarded to a system of your choice, say mgmt02.

**Goals:**
  * Your tasks:
  * Enable RDP on mgmt02 if you've not done so already
  * Create a named local administrator account if you've not done so already
  * Create the DMZ->LAN and LAN->MGMT rules necessary for RDP to connect to mgmt02
  * Research how to invoke an SSH connection from traveler to jump such that RDP connections in that tunnel are redirected to mgmt02.

***
## Prereqs
1. WAN-to-DMZ SSH Port 22 to Jump -> Set up during assessment
2. NAT Destination Rule WAN SSH to Jump's IP -> Set up during assessment
3. fw-mgmt has MGMT-to-LAN that allows MGMT to reach DMZ

# Prep
1. Navigate to `settings` -> `system` -> `Remote Desktop` -> `Turn ON`
2. `Control Panel` -> `System and Security` -> Under System `Allow Remote Access`
3. `Select Users` -> Add users

<img width="404" height="465" alt="image" src="https://github.com/user-attachments/assets/eb5d24be-f615-4dd7-b3f1-e2485e4635c6" />

4. Restart Computer

***

# New Firewall Rules
* We need to allow DMZ to LAN RDP from jump to mgmt02
* We need to allow SSH to Jump from DMZ to LAN (TCP 22)
* We need to allow RDP to mgmt01 from LAN to MGMT (TCP 3389)

## DMZ to LAN (edge01)
Note: I already have a rule 10 from the assessment. 
```
set firewall ipv4 name DMZ-to-LAN rule 20 description "ALLOW RDP from JUMP to MGMT"
set firewall ipv4 name DMZ-to-LAN rule 20 action accept
set firewall ipv4 name DMZ-to-LAN rule 20 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 20 source address 172.16.50.4
set firewall ipv4 name DMZ-to-LAN rule 20 destination address 172.16.200.11
set firewall ipv4 name DMZ-to-LAN rule 20 destination port 3389
```

## LAN to MGMT (fw-mgmt)
```
set firewall ipv4 name LAN-to-MGMT rule 40 description "ALLOW RDP from JUMP to MGMT"
set firewall ipv4 name LAN-to-MGMT rule 40 action accept
set firewall ipv4 name LAN-to-MGMT rule 40 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 40 source address 172.16.50.4
set firewall ipv4 name LAN-to-MGMT rule 40 destination address 172.16.200.11
set firewall ipv4 name LAN-to-MGMT rule 40 destination port 3389
```

***
# Invoke an SSH Connection from Traveler to Jump
According to research: The command `ssh -L 8888:172.16.200.11:3389 emma@10.0.17.130` forwards localhost:3389 on traveler through the SSH tunnel to jump and then on to mgmt02:3389. It connects to edge01's WAN IP (.130) which port-forwards the SSH session to jump. 

**Troubleshooting tip: I was originally using `ssh -L 3389:172.16.200.11:3389 emma@10.0.17.130` but it kept not allowing me to rdp because a console already existed. When I changed the port number to 8888 it let me through. 

## RDP through that tunnel
1. In a different powershell window: `mstsc /v:localhost:8888`
2. Success
