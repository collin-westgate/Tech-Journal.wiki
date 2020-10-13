_Learned about Windows Server Core and started to learn how to work with it and set  it up, as well as remote administration and setting up a file server._  
  
Configured fs01-collin as a file server on Windows Server Core, and used remote administration to do so from ad01-collin.  
All new material, learned a lot about it.  
  
  
&nbsp;  
Configs to remember:  
  
sconfig to set up IP, name and domain on Server Core  
  
ad01 uses File Services Tools and File Server Resource Manager Tools 
fs01 uses File Server and File Server Resource Manager  

netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes  
^^ run this on fs01 to allow file server management through the firewall.  
  
Quick SMB share set up in \\fs01-collin\sales

