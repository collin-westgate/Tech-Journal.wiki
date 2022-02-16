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
  
Zone policies:  
