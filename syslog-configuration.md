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
  
### File configurations for log01:
pull from https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf  
sudo -i  
cd /etc/rsyslog.d/  
wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf  
check with cat 03-sec350.conf  
  
### Log authpriv messages  
In /etc/rsyslog.d/sec350.conf:  
authpriv.* @172.16.50.5  
  
To send authentication messages from fw01 to log01:  
set system syslog host 172.16.50.5 facility authpriv level info  
commit  
save  



