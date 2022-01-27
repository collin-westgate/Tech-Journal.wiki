### To create the syslog server and client:  
  
### Opening up port 514 (log01):  
sudo firewall-cmd --zone=public --permanent --add-port=514/tcp  
sudo firewall-cmd --zone=public --permanent --add-port=514/udp  
sudo firewall-cmd --reload  
  
### Allowing messages to be received over ports 514 tcp and udp (log01):  
sudo vi /etc/rsyslog.conf  
  
uncomment lines:  
$ModLoad imudp  
$UDPServerRun 514  
  
$ModLoad imtcp  
$InputTCPServerRun 514  
  
### Create a configuration file on the client (web01):  
  
sudo nano /etc/rsyslog.d/sec350.conf  
user.notice @172.16.50.5  
  


