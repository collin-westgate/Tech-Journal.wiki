### To change the time configuration (on Ubuntu, CentOS, not vyos) 
  
In /etc/rsyslog.conf:  
Comment out the line: $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat  
sudo systemctl restart rsyslog
  