[Web Redundancy Demo](https://youtu.be/Cqics7iTYF4)

## HAProxy (01 & 02) Server Configuration (Ubuntu 18.04 Bionic Beaver)

* hostnamectl set-hostname ha01-ben
* apt-get update
* apt-get upgrade

* nano /etc/netplan/50-cloud-init.yaml
  * dhcp4: false
  * addresses: [10.0.6.11]   **(ha02 = 10.0.6.12)**
  * gateway4: 10.0.6.10
  * nameservers:
     * addresses: [10.0.6.10]
* netplan apply
*   
* add-apt-repository ppa:vbernat/haproxy-1.7
* apt update
* apt install haproxy
* nano /etc/haproxy/haproxy.cfg
  * frontend http-in
    * bind 10.0.6.10:9000
    * default_backend Web_Servers
  *
  * backend Web_Servers
    * balance roundrobin
    * mode tcp
    * server web01-ben 10.0.5.100:80
    * server web01-ben 10.0.5.101:80
* **Verify Config File** 
  * haproxy -c -f /etc/haproxy/haproxy.cfg
* systemctl restart haproxy.service
* systemctl status haproxy.service
*   
* apt-get install linux-headers-$(uname -r)
* apt-get install keepalived
* nano /etc/keepalived/keepalived.conf
  * vrrp_script chk_haproxy {
    * script "/usr/bin/killall -0 haproxy"
    * interval 2
    * weight 2
    * }
  * vrrp_instance OPT {
    * state MASTER   **(ha02 = BACKUP)**
    * interface ens160
    * virtual_router_id 20
    * priority 200   **(ha02 = 100)**
    * advert_int 1
    * authentication {
      * auth_type PASS
      * auth_pass hapassword
    * virtual_ipaddress {
      * 10.0.6.10/24
    * }
    * track_script {
      * chk_haproxy
    * }
  * }
* systemctl restart keepalived.service
* systemctl status keepalived.service
*   
* echo "net.ipv4.ip_nonlocal_bind = 1" >> /etc/sysctl.conf
* sysctl -p

## VyOS (01 & 02) Firewall Configuration (VyOS 1.3)
### Interfaces
* set interfaces ethernet eth0 address 10.0.17.12/24 **(vyos02 = 10.0.17.52/24)**
* set interfaces ethernet eth0 description "WAN"
* set interfaces ethernet eth1 address 10.0.5.2/24 **(vyos02 = 10.0.5.3/24)**
* set interfaces ethernet eth0 description "LAN"
* set interfaces ethernet eth2 address 10.0.6.2/24 **(vyos02 = 10.0.6.3/24)**
* set interfaces ethernet eth2 description "OPT"

### VRRP 
* set high-availability vrrp group wangroup2 interface eth0 
* set high-availability vrrp group wangroup2 no-preempt
* set high-availability vrrp group wangroup2 priority 200
* set high-availability vrrp group wangroup2 virtual-address 10.0.17.72/24
* set high-availability vrrp group wangroup2 152
* 
* set high-availability vrrp group langroup2 interface eth1
* set high-availability vrrp group langroup2 no-preempt
* set high-availability vrrp group langroup2 priority 200
* set high-availability vrrp group langroup2 virtual-address 10.0.5.1/24
* set high-availability vrrp group langroup2 vrid 10
* 
* set high-availability vrrp group optgroup2 interface eth2
* set high-availability vrrp group optgroup2 no-preempt
* set high-availability vrrp group optgroup2 priority 200
* set high-availability vrrp group optgroup2 virtual-address 10.0.6.1/24
* set high-availability vrrp group optgroup2 vrid 20

### NAT Destination
* set nat destination rule 15 destination port 22
* set nat destination rule 15 inbound-interface eth0
* set nat destination rule 15 protocol tcp
* set nat destination rule 15 translation-address 10.0.5.100
*  
* set nat destination rule 16 inbound-interface eth0
* set nat destination rule 16 protocol tcp
* set nat destination rule 16 translation address 10.0.6.10
* set nat destination rule 16 translation port 9000

### NAT Source
* set nat source rule 10 description "NAT FROM LAN TO WAN"
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 10.0.5.0/24
* set nat source rule 10 translation address masquerade
* set nat source rule 20 description "NAT FROM OPT TO WAN"
* set nat source rule 20 outbound-interface eth0
* set nat source rule 20 source address 10.0.6.0/24
* set nat source rule 20 translation address masquerade

### Static Route
* set protocols static route 0.0.0.0/24 next-hop 10.0.17.2

### DNS
* set service dns forwarding allow-from 10.0.5.0/24
* set service dns forwarding allow-from 10.0.6.0/24
* set service dns forwarding listen-address 10.0.5.2 **(vyos2 = 10.0.5.3)**
* set service dns forwarding listen-address 10.0.6.2 **(vyos2 = 10.0.6.3)**

### Name Server
* set name-server 10.0.17.2

## Web Server (01 & 02) Configuration (CentOS 7)
* yum -y update
* nano /var/www/html/index.html
  * web01-ben **(web02-ben)**
* nano /etc/httpd/httpd/conf/httpd.conf
  * Listen 80   **(Line 42)** 
*  
* firewall-cmd --add-services=http --permanent
* firewall-cmd --add-port=80/tcp --permanent --zone=public
* firewall-cmd --add-masquerade --permanent
* firewall-cmd --add-services=ssh --permanent
* firewall-cmd --add-port=22/tcp --permanent --zone=public
* firewall-cmd --add-masquerade --permanent




