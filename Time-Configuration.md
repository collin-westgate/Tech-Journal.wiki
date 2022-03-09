### To change the time configuration (on Ubuntu, CentOS, not vyos) 
  
In /etc/rsyslog.conf:  
Comment out the line: $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat  
sudo systemctl restart rsyslog
  
Check with a few test commands!  
logger -t test whattimeisit  
sudo cat /var/log/messages | grep whattimeisit  

Synchronize time:  
w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org  
net stop w32time  
net start w32time  
w32tm /resync  
w32tm /query /source  