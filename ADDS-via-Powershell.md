Open powershell as administrator  
  
Add-WindowsFeature AD-Domain-Services  
Install-ADDSForest -DomainName collinwestgate.local -InstallDNS  
A for yes to all and Enter  