### Set up ADDS  
Could use GUI, remember to install AD DS tools!  

Open powershell as administrator  
  
Add-WindowsFeature AD-Domain-Services  
Install-ADDSForest -DomainName collinwestgate.local -InstallDNS  
A for yes to all and Enter  
  
Remember to join wks01 to the correct DNS and to the collinwestgate.local domain (172.16.200.11 in this case!)  
  
### Reverse lookup zones  
Get-DNSServerZone to view zones  
MGMT, LAN and DMZ respectively reverse lookup zones (these might be incorrect, check if they add a .0 to the end of the zone!):  
Add-DnsServerPrimaryZone -NetworkID “172.16.200.0/28” -ReplicationScope “Domain”  
Add-DnsServerPrimaryZone -NetworkID “172.16.150.0/24” -ReplicationScope “Domain”  
Add-DnsServerPrimaryZone -NetworkID “172.16.50.0/29” -ReplicationScope “Domain”  
  
### A and PTR  
(Previously held powershell commands that were wrongly configured, significantly easier to just use wizard in DNS management)  
(Just add A and PTR for:  
172.16.50.3 web01  
172.16.150.2 fw01 (lan interface)  
172.16.200.2 fwmgmt01 (mgmt interface)  
172.16.200.11 mgmt01  
172.16.150.50 wks01  
172.16.200.10 log01  
)  
  
Don't forget to change log01 DNS to mgm01 (172.16.200.11)!  

### Some other useful things to note  
Turn off IE enhanced security config in local server to install chrome!  