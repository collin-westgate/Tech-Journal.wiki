### Set up ADDS  
Could use GUI, remember to install AD DS tools!  

Open powershell as administrator  
  
Add-WindowsFeature AD-Domain-Services  
Install-ADDSForest -DomainName collinwestgate.local -InstallDNS  
A for yes to all and Enter  
  
Remember to join wks01 to the correct DNS and to the collinwestgate.local domain (172.16.200.11 in this case!)  
  
### Reverse lookup zones  
Get-DNSServerZone to view zones  
MGMT, LAN and DMZ respectively reverse lookup zones:  
Add-DnsServerPrimaryZone -NetworkID “172.16.200.0/28” -ReplicationScope “Domain”  
Add-DnsServerPrimaryZone -NetworkID “172.16.150.0/24” -ReplicationScope “Domain”  
Add-DnsServerPrimaryZone -NetworkID “172.16.50.0/29” -ReplicationScope “Domain”  
  
### A and PTR  
web01:  
Add-DnsServerResourceRecordA -Name web01-collinwestgate -ZoneName collinwestgate.local -IPv4Address 172.16.50.3  
Add-DnsServerResourceRecordPtr -Name "web01-collinwestgate" -PtrDomainName "collinwestgate.local" -ZoneName "0.50.16.172.in-addr.arpa"  
  
fw01 (lan interface):  
Add-DnsServerResourceRecordA -Name fw01-collinwestgate -ZoneName collinwestgate.local -IPv4Address 172.16.150.2  
Add-DnsServerResourceRecordPtr -Name "fw01-collinwestgate" -PtrDomainName "collinwestgate.local" -ZoneName "150.16.172.in-addr.arpa"  
  
fwmgmt01 (mgmt interface):  
Add-DnsServerResourceRecordA -Name fwmgmt01-collinwestgate -ZoneName collinwestgate.local -IPv4Address 172.16.200.2  
Add-DnsServerResourceRecordPtr -Name "fwmgmt01-collinwestgate" -PtrDomainName "collinwestgate.local" -ZoneName "0.200.16.172.in-addr.arpa"  
  
mgmt01 (A should already be there, but for redundancy):  
Add-DnsServerResourceRecordA -Name mgmt01-collinwestgate -ZoneName collinwestgate.local -IPv4Address 172.16.200.11  
Add-DnsServerResourceRecordPtr -Name "mgmt01-collinwestgate" -PtrDomainName "collinwestgate.local" -ZoneName "0.200.16.172.in-addr.arpa"  
  
wks01 (A should already be there, but for redundancy):  
Add-DnsServerResourceRecordA -Name wks01-collinwestgate -ZoneName collinwestgate.local -IPv4Address 172.16.150.50  
Add-DnsServerResourceRecordPtr -Name "wks01-collinwestgate" -PtrDomainName "collinwestgate.local" -ZoneName "150.16.172.in-addr.arpa"  
  
log01:  
Add-DnsServerResourceRecordA -Name log01-collinwestgate -ZoneName collinwestgate.local -IPv4Address 172.16.200.10  
Add-DnsServerResourceRecordPtr -Name "log01-collinwestgate" -PtrDomainName "collinwestgate.local" -ZoneName "0.200.16.172.in-addr.arpa"  
  
Don't forget to change log01 DNS to mgm01 (172.16.200.11)!  