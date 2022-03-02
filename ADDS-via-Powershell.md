Open powershell as administrator  
  
Add-WindowsFeature AD-Domain-Services  
Install-ADDSForest -DomainName collinwestgate.local -InstallDNS  
A for yes to all and Enter  
  
Remember to join wks01 to the correct DNS (172.16.200.11 in this case!)