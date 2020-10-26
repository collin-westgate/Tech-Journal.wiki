Listing of the setup done for labs to set up DHCP on the Windows Server machine, ad01-collin  
  
Add Roles and Features, add the DHCP Server role.    
  
There should now be an alert to set up DHCP users/administrators. Set it up with the domain admin account (collin.westgate-adm).  
  
Go to Tools, DHCP. From there, navigate to IPv4, right click and create a New Scope.  
  
Set the name and description to what you want, range to 10.0.5.150 - 10.0.5.175, subnet mask to 255.255.255.0.  
  
Continue with other defaults, go with Yes when asked if you want to add DHCP options. Set the Default Gateway router to 10.0.5.2. It should already see DNS, but if not add 10.0.5.6. Continue clicking yes to activate the scope.  
  
