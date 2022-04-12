### Installation on traveler:  
https://www.wireguard.com/install/  
Create a new Wireguard Tunnel called mgmt-vpn  
(Add new empty tunnel)  

Public Key:  
Vopw6RrU0ag5VGTTrGlD/3ktmOAwKY7f+9f3XL6IlVI=  
  
### On edge01:  
set interfaces wireguard wg0 address '10.0.99.1/24'  
set interfaces wireguard wg0 peer traveler-collinwestgate allowed-ips '10.0.99.100/32'  
set interfaces wireguard wg0 peer traveler-collinwestgate public-key Vopw6RrU0ag5VGTTrGlD/3ktmOAwKY7f+9f3XL6IlVI=  
set interfaces wireguard wg0 port '51820'  
run generate pki wireguard key-pair install interface wg0  
  
Edge01 Public Key:  
dhm3TYmsXuQnyR4PyLR5gI3LIyfpN2b4mwQxXjVygBk=  
  
### On traveler, tunnel config:  
Address=10.0.99.100/32  
  
[Peer]  
PublicKey=dhm3TYmsXuQnyR4PyLR5gI3LIyfpN2b4mwQxXjVygBk=  
AllowedIPs=10.0.99.1/32, 172.16.200.0/28  
Endpoint=10.0.17.146:51820  
  
### Back on edge01:  
  
set firewall name VPN-to-LAN default-action drop  
set firewall name VPN-to-LAN enable-default-log  
set firewall name LAN-to-VPN default-action drop  
set firewall name LAN-to-VPN enable-default-log  
  
set firewall name LAN-to-VPN rule 1 action accept  
set firewall name LAN-to-VPN rule 1 state established enable  
  
set firewall name VPN-to-LAN rule 10 action accept  
set firewall name VPN-to-LAN rule 10 source address 10.0.99.100  
set firewall name VPN-to-LAN rule 10 destination address 172.16.200.11  
set firewall name VPN-to-LAN rule 10 destination port 3389  
set firewall name VPN-to-LAN rule 10 protocol tcp  
  
set zone-policy zone VPN interface wg0  
set zone-policy zone VPN from LAN firewall name LAN-to-VPN  
set zone-policy zone LAN from VPN firewall name VPN-to-LAN  
  
### On fw-mgmt:  
set firewall name LAN-to-MGMT rule 25 action accept  
set firewall name LAN-to-MGMT rule 25 source address 10.0.99.100  
set firewall name LAN-to-MGMT rule 25 destination address 172.16.200.11  
set firewall name LAN-to-MGMT rule 25 destination port 3389  
set firewall name LAN-to-MGMT rule 25 protocol tcp  
