To prevent root access via SSH:

Ensure you have another admin/wheel user, to create one use  -

useradd -aG wheel (user)  
passwd (user)  

Ensure you can log into this account through SSH to prevent locking yourself out. 
ssh (user)@(linuxserver)  

Use any text editor you like, nano in my case and change:  
nano /etc/ssh/sshd_config  

This line:  
#PermitRootLogin yes  

To this line:  
PermitRootLogin no  

Restart the sshd service (systemctl restart sshd, or just do the entire machine) and you should find you are no longer able to ssh root@(linuxserver), it will give you Permission Denied.  