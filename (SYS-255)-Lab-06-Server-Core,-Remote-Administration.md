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

_Mapping drives to groups with Group Policies_  
To start, go into Group Policy Management.  

Right-click on the domain (collin.local in this case) and create a new GPO. Once it is created, use "Link an existing GPO" to link it to whatever OU you are using.  

Right click on the new GPO and click edit, then go through User Configuration - Preferences - Windows Settings, and right click on Drive Maps. Create a new mapped drive from there.  

Set the action to "Create" and the location to the network drive (\\fs01-collin\Sales in this case). Check reconnect, and select a drive letter.  

Next, go into the "Common" tab and check "Item-level targeting". Click the Targeting button and click New Item, and add Security Group. Select your group using the ... button, click Ok, and Apply.  

To check that the changes were made, on a workstation logged in as a user in the group you selected, run gpupdate /force (or restart the computer) in a command line and then gpresult /scope user /r. You should see your GPO listed. Then check File Explorer to see if you can see the mapped drive in This PC!  
