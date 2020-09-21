Use the **nmtui** command in the command line to start.  
  
You will be presented with a screen listing all current connections, select the one you wish to configure.  
From there, scroll down to the IPv4 or IPv6 CONFIGURATION section, depending on what you're using.  
Hover over the **"Automatic"** next to it and switch it to **"Manual"**, it should now be static.  
  
From there, select **"Show"** in your configuration, and you should now be able to set the IP address, gateway, DNS servers, search domain, and several other options depending on your intended configuration.  
Once you're done, simply click the OK at the bottom, and you're free to leave the nmtui dialogue.  
  
To finish, restart your network connection using **systemctl restart network**, and test using **ifconfig** to see if your changes have taken place.