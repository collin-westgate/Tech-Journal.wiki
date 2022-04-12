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
