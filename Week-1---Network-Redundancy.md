[![Project 1 - Network Redundancy](https://youtu.be/fkYSG5nkhB0)](https://youtu.be/fkYSG5nkhB0)


# System Configurations

## VyOS 1 & 2 Configuration

### vSphere Client Configuration
Network Adapter: SEC440-01-LAN | SEC440-01-WAN

### Set up Static Route
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

### Set up Interfaces
* set interfaces ethernet eth0 address 10.0.17.12/24
* set interfaces ethernet eth0 description "WAN" 
* set interfaces ethernet eth1 address 10.0.5.2/24
* set interfaces ethernet eth1 description "LAN"
* set interfaces ethernet eth2 address 10.0.6.2/24
* set interfaces ethernet eth2 description "OPT" 

### Set up VRRP Group - Langroup2 
* set high-availability vrrp group langroup2 vrid 10 
* set high-availability vrrp group langroup2 eth1
* set high-availability vrrp group langroup2 no-preempt 
* set high-availability vrrp group langroup2 priority 200
* set high-availability vrrp group langroup2 virtual-address 10.0.5.1/24
* commit
* save
* (Optgroup2 configuration: "20" | "eth2" | "no-preempt" | "200" | "10.0.6.1/24")
* (Wangroup2 configuration: "152" | "eth0" | "no-preempt" | "200" | "10.0.17.72/24")

### Set up Network Address Translation
* set nat source rule 10 description “NAT FROM LAN to WAN” 
* set nat source rule 10 outbound-interface eth0 
* set nat source rule 10 source address 10.0.5.0/24 
* set nat source rule 10 translation address masquerade 
* set nat source rule 10 description “NAT FROM OPT to WAN” 
* set nat source rule 10 outbound-interface eth0 
* set nat source rule 10 source address 10.0.6.0/24 
* set nat source rule 10 translation address masquerade 
* commit 
* save 

### Set up DNS (VyOS1: x=2) (VyOS2: x=3)
* set service dns forwarding listen-address 10.0.5.x 
* set service dns forwarding allow from 10.0.5.0/24 
* set service dns forwarding listen-address 10.0.6.x 
* set service dns forwarding allow from 10.0.6.0/24 
* set service dns forwarding system 
* commit
* save

### Set up SSH Port Forwarding
* set nat destination rule 15 destination port 22
* set nat destination rule 15 inbound-interface eth0
* set nat destination rule 15 protocol tcp
* set nat destination rule 15 translation address 10.0.5.100
* commit
* save

### Set up HTTP Port Forwarding
* set nat destination rule 16 destination port 80
* set nat destination rule 16 inbound-interface eth0
* set nat destination rule 16 protocol tcp
* set nat destination rule 16 translation address 10.0.5.100
* commit
* save

## Ubuntu-Lan Configuration
### vSphere Client Configuration
Network Adapter: SEC440-01-LAN

### Network Configurations
* Hostname: ubuntu-lan
* IP Address: 10.0.5.6/24
* Gateway: 10.0.5.1
* DNS Servers: 10.0.5.1 | 10.0.5.2 | 10.0.5.3

## Ubuntu-Wan Configuration
### vSphere Client Configuration
Network Adapter: SEC440-01-WAN

### Network Configurations
* Hostname: ubuntu-wan
* IP Address: 10.0.17.32/24
* Gateway: 10.0.17.2
* DNS Servers: 10.0.17.2

## Web01 Configuration

### vSphere Client Configuration
Network Adapter: SEC440-01-LAN

### Network Configurations
* Hostname: web01-benjamin.hosker
* IP Address: 10.0.5.100/24
* Gateway: 10.0.5.1
* DNS Servers: 10.0.5.1 | 10.0.5.2 | 10.0.5.3

### Set up Web Server
* yum install httpd
* systemctl start httpd
* systemctl enable httpd
* systemctl status httpd
* firewall-cmd ––permanent ––add-port=80/tcp
* firewall-cmd ––reload
* nano /var/www/html/index.html | "Welcome to SEC-440-01 ... Web01-ben"

### Set up SSH
* yum –y install openssh-server openssh-clients
* systemctl start sshd
* systemctl enable sshd
* systemctl status sshd
* firewall-cmd ––permanent ––add-port=22/tcp
* firewall-cmd ––reload
* nano /etc/ssh/sshd_config | PermitRootLogin _no_

# Test Plan
| Test | Description | Command |
| ---- | ----------- | ------- |
| 1 | From ubuntu-wan, curl vyos1 eth0 to see if HTTP port forwarding works | curl HTTP://10.0.17.12 |
| 2 | From ubuntu-wan, curl vyos2 eth0 to see if it fails since vyos1 is active | curl HTTP://10.0.17.52 |
| 3 | From ubuntu-wan, curl vrrp eth0 for LAN to see if it vrrp is functioning | curl HTTP://10.0.17.72 |
| 4 | View arp table on ubuntu-wan to see vrrp point to active vyos server | arp -a |
| 5 | SSH from ubuntu-wan using mfa via port forward on vrrp address | ssh ben@10.0.17.72 |
| 6 | View arp table on ubuntu-lan to determing gateway | arp -a |
| 7 | Test for gateway redundancy by bringing down vyos systems one at a time | disconnect vyos system via vsphere |
| 8 | Repeat tests 1-4 while vyos1 is down | see 1-4 |
| 9 | tracepath to champlain.edu to determine physical route | tracepath -m 3 champlain.edu |