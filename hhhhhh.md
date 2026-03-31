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

# Prep
1. Navigate to `settings` -> `system` -> `Remote Desktop` -> `Turn ON`
2. `Control Panel` -> `System and Security` -> Under System `Allow Remote Access`
3. `Select Users` -> Add users

<img width="404" height="465" alt="image" src="https://github.com/user-attachments/assets/eb5d24be-f615-4dd7-b3f1-e2485e4635c6" />

4. Restart Computer

***
