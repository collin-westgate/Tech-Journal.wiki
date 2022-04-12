### Rocky firewall:  
systemctl enable --now firewalld  
  
sudo firewall-cmd --new-zone=allowed --permanent  
sudo firewall-cmd --zone=public --remove-service ssh  
sudo firewall-cmd --runtime-to-permanent (to save!)  
sudo firewall-cmd --zone=allowed --add-source=172.16.200.11  
sudo firewall-cmd --zone=allowed --add-service=ssh  
sudo firewall-cmd --zone=allowed --add-port=22/tcp  
sudo firewall-cmd --runtime-to-permanent (to save!)  