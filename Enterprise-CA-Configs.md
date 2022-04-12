### Rocky firewall:  
systemctl enable --now firewalld  
  
sudo firewall-cmd --new-zone=allowed --permanent  
sudo firewall-cmd --zone=public --remove-service ssh  
sudo firewall-cmd --runtime-to-permanent (to save!)  
sudo firewall-cmd --zone=allowed --add-source=172.16.200.11  
sudo firewall-cmd --zone=allowed --add-service=ssh  
sudo firewall-cmd --zone=allowed --add-port=22/tcp  
sudo firewall-cmd --runtime-to-permanent (to save!)  
  
### Rocky CA:  
  
A good guide:  https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8  
  
sudo dnf install epel-release  
sudo dnf install easy-rsa  
