## VyOS Configuration

### vSphere Client Configuration
Network Adapter: SEC440-01-LAN | SEC440-01-WAN

### Set up Network Address Translation
* configure 
* set nat source rule 10 description “NAT FROM DMZ to WAN” 
* set nat source rule 10 outbound-interface eth0 
* set nat source rule 10 source address 10.0.5.0/24 
* set nat source rule 10 translation address masquerade 
* commit 
* save 

### Set up DNS
* set service dns forwarding listen-address 10.0.5.1 
* set service dns forwarding allow from 10.0.5.0/24 
* set service dns forwarding listen-address 10.0.17.72 
* set service dns forwarding allow from 10.0.17.0/24 
* 
* commit
* save

### Set up HTTP Port Forwarding
* set nat destination rule 10 destination port 80
* set nat destination rule 10 inbound-interface eth0
* set nat destination rule 10 protocol tcp
* set nat destination rule 10 translation address 10.0.5.100
* commit
* save

### Set up SSH Port Forwarding
* set nat destination rule 15 destination port 22
* set nat destination rule 15 inbound-interface eth0
* set nat destination rule 15 protocol tcp
* set nat destination rule 15 translation address 10.0.5.100
* commit
* save

## Web01 Configuration

### vSphere Client Configuration
Network Adapter: SEC440-01-LAN