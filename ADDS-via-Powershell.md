Open powershell as administrator  
  
Add-WindowsFeature AD-Domain-Services  
Install-ADDSForest -DomainName collinwestgate.local -InstallDNS  
A for yes to all and Enter  
  
Remember to join wks01 to the correct DNS (172.16.200.11 in this case!)  
  
Get-DNSServerZone to view zones  
MGMT, LAN and DMZ respectively reverse lookup zones:  
Add-DnsServerPrimaryZone -NetworkID “172.16.200.0/28” -ReplicationScope “Domain”  
Add-DnsServerPrimaryZone -NetworkID “172.16.150.0/24” -ReplicationScope “Domain”  
Add-DnsServerPrimaryZone -NetworkID “172.16.50.0/29” -ReplicationScope “Domain”  
