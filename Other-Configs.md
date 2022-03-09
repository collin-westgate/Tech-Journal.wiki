### Set IP in ubuntu cli:  
sudo nano /etc/netplan/*.yaml  

addresses: [172.16.50.4/29]  
gateway4: 172.16.50.2  
  
### Make passwordless account in Ubuntu:  
In jump:  
sudo adduser collinwestgate -disabled-password  

In rw01:  
ssh-keygen -t rsa -b 4096  
sudo adduser collinw  
su - collinw  
mkdir ~/.ssh  
sudo cp /home/collinwestgate/.ssh/id_rsa.pub /home/collinw/.ssh/authorized_keys  
sudo passwd -d collinw  