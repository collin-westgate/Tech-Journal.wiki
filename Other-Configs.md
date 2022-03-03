### Set IP in ubuntu cli:  
sudo ip addr add 172.16.50.4/29 dev ens160  
  
### Make passwordless account in Ubuntu:  
ssh-keygen -t rsa -b 4096  
sudo adduser collinw  
su - collinw  
mkdir ~/.ssh  
sudo cp /home/collinwestgate/.ssh/id_rsa.pub /home/collinw/.ssh/authorized_keys  
sudo passwd -d collinw  