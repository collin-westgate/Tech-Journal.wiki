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
mkdir ~/easy-rsa  
ln -s /usr/share/easy-rsa/3/* ~/easy-rsa/  
chmod 700 /home/sammy/easy-rsa  
cd ~/easy-rsa  
./easyrsa init-pki  
  
nano vars  
  
set_var EASYRSA_REQ_COUNTRY    "US"  
set_var EASYRSA_REQ_PROVINCE   "Vermont"  
set_var EASYRSA_REQ_CITY       "Burlington"  
set_var EASYRSA_REQ_ORG        "Champlain College"  
set_var EASYRSA_REQ_EMAIL      "admin@sec350.net"  
set_var EASYRSA_REQ_OU         "SEC350"  
set_var EASYRSA_ALGO           "ec"  
set_var EASYRSA_DIGEST         "sha512"  
  
./easyrsa build-ca  
  
Get the certificate with cat ~/easy-rsa/pki/ca.crt    
  
### On nginx:  
  
Run 'export TERM=linux' to view nano/vim in powershell!  
  
Copy the certificate into /tmp/ca.crt 
  
sudo cp /tmp/ca.crt /usr/local/share/ca-certificates/  
update-ca-certificates  
  
### Creating and signing certificate request:  
sudo apt install openssl
  