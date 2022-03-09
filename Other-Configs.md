To capture configs:  
show configuration commands | grep -v "syslog\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"  
  
### Set IP in ubuntu cli:  
sudo nano /etc/netplan/*.yaml  

addresses: [172.16.50.4/29]  
gateway4: 172.16.50.2  
nameservers:  
addresses: [172.16.50.2]  
  
### Make passwordless account in Ubuntu:  
In jump:  
sudo adduser collinwestgate -disabled-password  

In rw01 remoted from mgmt01:  
ssh-keygen -t rsa -b 4096  
copy the contents of /home/collinwestgate/.ssh/id_rsa.pub into notepad in mgmt01  
Be sure to remove the .ssh/known_hosts file!  

SSH into jump from mgmt01:  
sudo bash -c 'echo \<key\> > /home/collinwestgate/.ssh/authorized_keys'  
  
sudo mkdir /home/collinwestgate/.ssh  
sudo chmod 700 /home/collinwestgate/.ssh  
sudo chmod 600 /home/collinwestgate/.ssh/authorized_keys  
sudo chown collinwestgate /home/collinwestgate/.ssh  
sudo chown collinwestgate /home/collinwestgate/.ssh/authorized_keys  
  
### Send authentication events from jump to Graylog  
sudo nano /etc/rsyslog.d/sec350.conf  
auth,authpriv.* @172.16.200.10:1514;RSYSLOG_SyslogProtocol23Format  
systemctl restart rsyslog  
  
  
### Things to remember for assessment:  
https://ubuntu.com/server/docs/network-dhcp  

For Nginx:  
let the machine out to the web via firewall to WAN  
sudo apt update  
sudo apt install nginx  
'sudo ufw' for firewall stuff once nginx installed  
sudo nano /var/www/html/index.html  
  
sudo systemctl restart/status nginx  

For SSH windows keypair:  
ssh-keygen -b 4096  
notepad C:\Users\collinwestgate/ssh/id_rsa.pub  
  
same process as above for new passwordless user  