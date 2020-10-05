## Lab Reflections

## Week 1 - Network Redundancy
* Issue:
  * Configuring two systems relatively the same way can be a tedious job
  * VyOS 01 & 02 share many of the same commands (dns, network configurations, VRRP groups)
* Solution:
  * Configuration scripting is possible with the _/opt/vyatta/etc/functions/script-template_ file
  * Scripting will make for a quicker configuration of systems, allowing for more time spent troubleshooting other system issues or to improve the efficiency of the network. 

## Week 2 - Web Redundancy
* Issue:
  * Functionality of HAProxy and Keepalived was difficult to obtain
* Solution:
  * Other services are possible to complete the same job of utilizing proxy in the network. 
  * NGINX is a proxy service that could have been implemented, possibly being more successfully than HAProxy

## Week 3 - Web Application & Database Redundancy
* CURRENTLY BEING WORKED ON
* Issues:
* Solution: 