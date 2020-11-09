## Description
Here, we dive into establishing a functioning Kerberos environment; this includes configuring ADDS, DNS, DHCP, and an accessible file share in our VM LAN network. We use the following systems to make this possible: Windows Server 2019 Standard (ad01-ben), Windows Server Core 2019 (fs01-ben), Windows 10 Workstation (wks01-ben), and Ubuntu 20.04 (xubuntu-lan). Ad01-ben has the responsibilities of ADDS, DNS, and DHCP, fs01-ben creates and holds the network file share, wks01-ben was used to test the availability of the file share and to generate Kerberos packets, and xubuntu-lan was used to test file share availability and capture exchanges of Kerberos packets via Wireshark.


## Documentation
### Windows Server 2019 Standard Configuration
#### Configure Network Setting & Hostname
* IP = 10.0.5.5
* Subnet = 255.255.255.0
* Gateway = 10.0.5.2 (VyOS LAN Interface)
* DNS = 127.0.0.1 
* Hostname = ad01-ben

#### Add new users (normal & Domain Admin)
Server Manager -> Tools (top right) -> click "Active Directory Users and Computers" -> right-click "Users" -> click "New > User"  

_For new normal user_
* Enter new user information 
* Enter user password and desired password settings
* Click "Finish"  

_For new Domain Admin_
* Enter new user information 
* Enter user password and desired password settings
* Click "Finish" 
* Right-click new user from list -> click "Add to a group"
* Enter "domain admins" into field -> click "Check Names"
* Click "OK"

#### Install Active Directory Services, DNS, DHCP (Configure w/ Server Manager)
Select _Add Roles and Features_
* Click "next" at "Before You Begin"
* Click "next" at "Select Installation Type" 
* Select local server at " Server Selection"
* Select "Active Directory Domain Services", "DNS Server", and "DHCP Server" at "Server Roles"
* Click "next" at "Select Features"
* Click "next" at "Active Directory Domain Services", "DNS Server", and "DHCP Server" screens
* Click "Install"
* After installation, click "Promote this server to a domain controller"
* Select "Add a new forest" and name a new domain
  * Root domain name = ben.local
* Leave defaults and add DSRM password at "Domain Controller Options"
* DO NOT click "Create DNS delegation" at "DNS Options"
* Click "next" at "Additional Options", "Paths", "Review Options", and "Prerequisites Check"
* Click "Install"
* Log in after reboot  
* Join new domain
  * Setting -> System -> About -> System Info -> Change Settings (Computer name, domain, and workgroup settings) -> Change -> Member of -> Domain 
  * Enter name of the domain
  * Click "OK"

#### Configure Reverse DNS Lookup Zones (Configure w/ DNS Manager)
Server Manager -> select DNS -> right click DNS Server -> open DNS Manager
* Expand domain server -> right-click "Reverse Lookup Zone" -> click "New Zone"
* Select Primary zone 
* Select IPv4 Reverse Lookup Zone
* Select Network ID and enter network 
  * Network ID: 10.0.5  

_For static IP entry_
* Expand "Forward Lookup Zones"
* Right-click domain and select "New Host (A or AAAA)"
* Add configuration for a new host
* Select "Create associated pointer (PTR) record"

#### Configure DHCP Server Options
Server Manager -> select DHCP -> right-click DHCP Server -> open DHCP Manager
* Right-click DHCP server -> click "Authorize"
* Expand DHCP server -> right-click "IPv4" -> click "Refresh"
* Right-click "IPv4" -> click "New Scope"
* Enter desired IP ranger for new addresses joining the network
* Enter desired duration for the IP lease length
* Click "Yes, I want to configure these options now"
* Click "next" for remaining screens to activate the new DHCP Client scope

### Windows Server Core 2019 Configuration
#### Configure Configure Network Setting, Hostname, Domain
* _sconfig_
* Change "Computer Name"
  * fs01-ben
* Change "Network Settings"
  * IP = 10.0.5.7
  * Subnet = 255.255.255.0
  * Gateway = 10.0.5.2 (VyOS LAN Interface)
  * DNS = 10.0.5.5 (ad01-ben address) 
* Change Domain/Workgroup
  * (D)omain
  * Enter domain name
  * Enter authorized domain\user (newly added Domain Admin)
* Exit sconfig

#### Create new file share
* Create a new directory path for shared folder
  * New-Item -Path "C:\Shares" -Name "kerberos-share" -ItemType "directory"
* Create a shared document for folder
  * Net-Item C:\Shares\kerberos-share\kerberos-share.txt
* Share new folder/file with network (specific users on network)
  * New-SmbShare -Name "kerberos-share" -Path "C:\Shares\kerberos-share" -FullAccess "_domain\user_", "_domain\user_", "_domain\user_
* Check access to file share on another system (ex: ad01-ben) 
  * Open file manager
  * Select Network
  * In search bar, enter: "\\_hostname_" (ex: \\fs01-ben)
  * Access new file share and view the document inside (kerberos-share.txt)

### Windows 10 Workstation Configuration
#### Configure Network Setting & Hostname
* IP = dhcp
* Subnet = dhcp
* Gateway = dhcp
* DNS = 10.0.5.5 
* Hostname = wks01-ben
* Join new domain
  * Setting -> System -> About -> System Info -> Change Settings (Computer name, domain, and workgroup settings) -> Change -> Member of -> Domain 
  * Enter name of the domain
  * Click "OK"

#### Check Access to network file share
 * Open file manager
  * Select Network
  * In search bar, enter: "\\_hostname_" (ex: \\fs01-ben)
  * Access new file share and view the document inside (kerberos-share.txt)
  

