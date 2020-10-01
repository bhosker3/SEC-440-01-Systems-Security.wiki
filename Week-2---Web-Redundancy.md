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
  * bind 10.0.17.72:8080
  * mode http
  * default_backend Web_Servers
  *
  * backend Web_Servers
  * mode http
  * balance roundrobin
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
* set high-availability vrrp group optgroup2 virtual address 10.0.6.10/24
* set nat destination rule 16 destination port 80
* set nat destination rule 16 inbound-interface eth0
* set nat destination rule 16 protocol tcp
* set nat destination rule 16 translation address 10.0.6.10
* set nat destination rule 16 translation port 8080
* set service dns listen-address 10.0.6.10

## Web Server (01 & 02) Configuration (CentOS 7)
* yum -y update
* nano /var/www/html/index.html
  * web01-ben **(web02-ben)**
* nano /etc/httpd/httpd/conf/httpd.conf
  * Listen 80   **(Line 42)** 
* firewall-cmd --list-all
* firewall-cmd --add-services=http --permanent
* firewall-cmd --add-port=80/tcp --permanent --zone=public
* firewall-cmd --add-masquerade --permanent




