### To create the syslog server and client:  
  
### Opening up port 514:  
sudo firewall-cmd --zone=public --permanent --add-port=514/tcp  
sudo firewall-cmd --zone=public --permanent --add-port=514/udp  
sudo firewall-cmd --reload  