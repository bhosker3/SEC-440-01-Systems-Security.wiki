## Description
This lab implements the Wireguard VPN tunnel to connect a remote Ubuntu server, buried behind redundant routers and nat rules in an existing network, to 2 ECS instances. An Ubuntu and Windows Server is being hosted on AWS, where Ubuntu is running the Wireguard service. The goal of this project was to secure the Windows Server (no public IP address) by only having it accessible through a Wireguard tunnel. This documentation allows for a remote system to successfully traverse through the tunnel and access the Windows Server through Remmina RDP.

## Documentation
### Ubuntu Server 20.04
* _From EC2 Manager, auto assign public IP address_
* _Create a new security group ("wireguard-security-group")_
  * Inbound Rules
    * Custom UDP  | UDP  | 51900 | 0.0.0.0/0
    * SSH         | TCP  | 22    | 0.0.0.0/0
    * RDP         | TCP  | 3389  | _wireguard-security-group_
    * ALL ICMP    | ICMP | ALL   | _wireguard-security-group_
  * Outbound Rules
    * All traffic | All  | all   | 0.0.0.0/0
* _SSH from host system into the new Ubuntu instance_
* apt-get update
* apt-get install wireguard
#### Generate Keys on AWS & Ubuntu-Lan
* cd /etc/wireguard
* umask 077; wg genkey | tee privatekey | wg pubkey > up
#### Network Configuration on AWS
* ip link add wg0 type wireguard
* ip addr add 10.0.101.1/24 dev wg0
* wg set wg0 private-key privatekey 
* wg set wg0 listen-port 51900
* ip link set wg0 up
#### Network Configuration on Ubuntu-Lan
* ip link add wg0 type wireguard
* ip addr add 10.0.101.2/24 dev wg0
* wg set wg0 private-key privatekey
* wg set wg0 listen-port 51900
* ip link set wg0 up
#### Peer Set on AWS (copy Ubuntu-lan public key wg)
* wg set wg0 peer oqgzteD6GOs4PuU92BpaNZcDq4LE7dMAxn2I8Qk2XHM=
#### Peer Set on Ubuntu-lan (copy AWS public key wg)
* wg set wg0 peer TLTwxD2xH0etX8ecxjG3XpV1XWm0nB+VQgtRF0tO2gw=
#### Write Config
wg showconf wg0 | tee /etc/wireguard/wg0.conf
#### Stop & Start Wireguard
* wg-quick down wg0
* wg-quick up wg0
#### Set IP Forwarding
* sysctl -w net.ipv4.ip_forward=1
* sysctl -p
### Windows Server 2019 Base
* Place server in same VPC and Subnet as the Ubuntu 20.04 LTS
* Disable public IP
* add to wireguard-security-group
* add inbound rule to allow RDP | 3389 to wireguard-security-group
* add inbound rule to allow ICMP | ALL to wireguard-security-group
### Install Remmina RDP Service
* add-apt-repository ppa:remmina-ppa-team/remmina-next
* apt-get update
* _use remmina to connect to the IP address & port 3389 of the Windows Server

