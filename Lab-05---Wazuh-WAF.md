# Objective
The goal of this lab is to add a Web Application Firewall (WAF) to web01. 

***
# Adding Software to Web01 

## WAN-to-DMZ
If not already present, we need to add a new permanent rule to Vyos such that established connections from the DMZ-to-WAN are allowed back through the WAN-to-DMZ firewall.  If that rule (typically rule 1) is not there, then add it.

```
set firewall ipv4 name WAN-to-DMZ rule 1 description "ALLOW TRAFFIC BACK FROM DMZ to WAN"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
```

## DMZ-to-WAN
Again, we may need to add a temporary rule for software updates that we either delete, disable or discard when complete.  This rule should have the following characteristics.
Set the rule number to 999 or similar
Set the action to accept (this is wide open)
Set the source ip address to be the web server

```
set firewall ipv4 name DMZ-to-WAN rule 999 description "TEMP RULES FOR UPDATE"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3

## Add mod_security to web01-emma
1. web01-emma -> `sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`
2. Disable the firewall rule -> `set firewall ipv4 DMZ-to-WAn rule 999 disable`
3. Restart httpd on web01-emma -> `sudo httpd -M | grep security2`

# Download a PHP Webshell 
1. Reenable rule 999 -> `delete firewall ipv4 name DMZ-to-WAN rule 999 disable`
2. Install ifconfig -> `sudo dnf install net-tools`
3. `cd /var/www/html` -> `sudo vi shell.php` -> Paste in this simple [webshell](https://gist.github.com/joswr1ght/22f40787de19d80d110b37fb79ac3985)<br>
<img width="810" height="383" alt="image" src="https://github.com/user-attachments/assets/ba3cb4fa-c9c6-41e9-8355-e0bfb4366a73" /><br>
4. Access it from rw01<br>

