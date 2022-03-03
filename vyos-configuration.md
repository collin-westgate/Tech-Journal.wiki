Per the lab:  
vyOS is a fully functional but console based network appliance and it is a favorite among networking and security professionals.  
  
### Setting the hostname:  
  
configure  
set system host-name fw1-collinwestgate  
commit  
save  
exit  
  
### Interfaces:  
Set descriptions:  
configure  
set interfaces ethernet eth0 description SEC350-WAN  
commit  
save  
exit  
  
Set IPs:  
set interfaces ethernet ethX address IPADDRESS/MASK  
  
### Gateway and dns:  
  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
set system name-server 10.0.17.2  
  
### nat and dns forwarding:  
  
NAT:  
configure  
set nat source rule 10 description "NAT FROM DMZ to WAN"  
set nat source rule 10 outbound-interface eth0  
set nat source rule 10 source address 172.16.50.0/29  
set nat source rule 10 translation address masquerade  
commit  
save  

DNS forwarding:  
set service dns forwarding listen-address 172.16.50.2  
set service dns forwarding allow-from 172.16.50.0/29  
set service dns forwarding system  
commit  
save  

set nat destination rule 25 description HTTP->WEB01  
set nat destination rule 25 destination port 80  
set nat destination rule 25 inbound-interface eth0  
set nat destination rule 25 protocol tcp  
set nat destination rule 25 translation address 172.16.50.3  
set nat destination rule 25 translation port 80  
  
set nat destination rule 25 description SSH->Jump  
set nat destination rule 25 destination port 22  
set nat destination rule 25 inbound-interface eth0  
set nat destination rule 25 protocol tcp  
set nat destination rule 25 translation address 172.16.50.4  
set nat destination rule 25 translation port 22  
 
### SSH  
 
Change default password:  
configure  
set system login user vyos authentication plaintext-password [password]  
commit  
save  
  
Enable SSH:
configure  
set service ssh  
commit  
save  
  
On the system SSH-ing in:  
  
mkdir –p $HOME/.ssh  
chmod 0700 $HOME/.ssh  
ssh-keygen  
ssh-copy-id username@<server_IP>  
  
### Reflections:  
Had some difficulty remembering how specifically to set up SSH, but beyond that it's been smooth sailing with vyos.  
  
  
## Firewall Setup (starting from Lab 4.2)
  
### Zone policies:  
### fw01:  
set zone-policy zone WAN interface eth0  
set zone-policy zone DMZ interface eth1  
set zone-policy zone LAN interface eth2  
  
set firewall name WAN-to-DMZ default-action drop  
set firewall name WAN-to-DMZ enable-default-log  
set firewall name DMZ-to-WAN default-action drop  
set firewall name DMZ-to-WAN enable-default-log  
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ  
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN  
  
set firewall name WAN-to-DMZ rule 10 action accept  
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3  
set firewall name WAN-to-DMZ rule 10 destination port 80  
set firewall name WAN-to-DMZ rule 10 protocol tcp  
set firewall name WAN-to-DMZ rule 10 description "Allow WAN access to Web01 HTTP"  
  
set firewall name DMZ-to-WAN rule 1 action accept  
set firewall name DMZ-to-WAN rule 1 state established enable  
  
set firewall name DMZ-TO-LAN default-action drop  
set firewall name DMZ-TO-LAN enable-default-log  
set firewall name LAN-TO-DMZ default-action drop  
set firewall name LAN-TO-DMZ enable-default-log  
set zone-policy zone DMZ from LAN firewall name LAN-TO-DMZ  
set zone-policy zone LAN from DMZ firewall name DMZ-TO-LAN  
  
set firewall name LAN-to-DMZ rule 10 action accept  
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3  
set firewall name LAN-to-DMZ rule 10 destination port 80  
set firewall name LAN-to-DMZ rule 10 protocol tcp  
set firewall name LAN-to-DMZ rule 10 description "Allow LAN access to Web01 HTTP"  

set firewall name DMZ-to-LAN rule 1 action accept  
set firewall name DMZ-to-LAN rule 1 state established enable  
set firewall name DMZ-to-LAN rule 10 action accept 
set firewall name DMZ-to-LAN rule 10 destination port 1514  
set firewall name DMZ-to-LAN rule 10 protocol udp  
  
set firewall name LAN-TO-WAN default-action drop  
set firewall name LAN-TO-WAN enable-default-log  
set firewall name WAN-TO-LAN default-action drop  
set firewall name WAN-TO-LAN enable-default-log  
set zone-policy zone WAN from LAN firewall name LAN-TO-WAN  
set zone-policy zone LAN from WAN firewall name WAN-TO-LAN  
  
set firewall name LAN-to-WAN rule 10 action accept  

set firewall name WAN-to-LAN rule 1 action accept  
set firewall name WAN-to-LAN rule 1 state established enable  
  
### fw-mgmt:  
  
set zone-policy zone LAN interface eth0  
set zone-policy zone MGMT interface eth1  
  
set firewall name LAN-TO-MGMT default-action drop  
set firewall name LAN-TO-MGMT enable-default-log  
set firewall name MGMT-TO-LAN default-action drop  
set firewall name MGMT-TO-LAN enable-default-log  
set zone-policy zone MGMT from LAN firewall name LAN-TO-MGMT  
set zone-policy zone LAN from MGMT firewall name MGMT-TO-LAN  
  
set firewall name LAN-to-MGMT rule 1 action accept  
set firewall name LAN-to-MGMT rule 1 state established enable  
set firewall name LAN-to-MGMT rule 10 action accept 
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10  
set firewall name LAN-to-MGMT rule 10 destination port 1514  
set firewall name LAN-to-MGMT rule 10 protocol udp  
set firewall name LAN-to-MGMT rule 15 action accept 
set firewall name LAN-to-MGMT rule 15 destination address 172.16.200.10  
set firewall name LAN-to-MGMT rule 15 protocol icmp  
  
set firewall name MGMT-to-LAN rule 10 action accept  
### Reflections (4.1 and 4.2)  
Labs that looked relatively difficult, but ended up alright. Just setting a few things and making sure connections work, I didn't really run into many issues.  
  
  
### fw01 ssh:  
delete service ssh listen-address 0.0.0.0  
set service ssh listen-address 172.16.150.2  
set service ssh loglevel verbose  
  
### fwmgmt-01 ssh:  
delete service ssh listen-address 0.0.0.0  
set service ssh listen-address 172.16.200.2  
set service ssh loglevel verbose  
  
### fw01 and fwmgmt-01 new facility and level:  
set system syslog host 172.16.200.10 facility kern level debug  
set system syslog host 172.16.200.10 format octet-counted  
set system syslog host 172.16.200.10 port 1514  
sudo systemctl restart rsyslog  
  
### fw01 allow mgmt01 ssh to web01  
set firewall name LAN-to-DMZ rule 15 action accept 
set firewall name LAN-to-DMZ rule 15 destination address 172.16.50.3  
set firewall name LAN-to-DMZ rule 15 source address 172.16.150.3  
set firewall name LAN-to-DMZ rule 15 destination port 22  
set firewall name LAN-to-DMZ rule 15 protocol tcp  
  
### fw01 allow ntp to web01:  
  
set firewall name DMZ-to-WAN rule 10 action accept  
set firewall name DMZ-to-WAN rule 10 source address 172.16.50.3  
set firewall name DMZ-to-WAN rule 10 destination port 123  
set firewall name DMZ-to-WAN rule 10 protocol udp  
set firewall name DMZ-to-WAN rule 10 description "Allow NTP to web01"  
  
set firewall name WAN-to-DMZ rule 1 action accept  
set firewall name WAN-to-DMZ rule 1 state established enable  

### fwmgmt01 allow range on LAN to have any connection with MGMT01  
set firewall name LAN-to-MGMT rule 20 action accept  
set firewall name LAN-to-MGMT rule 20 source address 172.16.150.50-172.16.150.100  
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.11  

### fw01 and fwmgmt01 allow mgmt01 to ssh into any dmz server:  
delete firewall name LAN-to-DMZ rule 15 destination address 172.16.50.3  

### fw01 allow SSH into jump  
set firewall name WAN-to-DMZ rule 15 action accept  
set firewall name WAN-to-DMZ rule 15 description "Allow SSH to jump"  
set firewall name WAN-to-DMZ rule 15 destination address 172.16.50.4  
set firewall name WAN-to-DMZ rule 15 destination port 22  
set firewall name WAN-to-DMZ rule 15 protocol tcp  