## Description
This week we look at connecting to our AD via LDAP; I established Certification Authority and Lightweight Directory Services on my AD. As for the client-side that performed the connection, I downloaded LDAP Admin on my Windows workstation. This page will provide documentation for the establishment of a CA, LDS, and LDAP Admin. 


## Documentation
### Windows Server 2019 Standard Configuration
#### Configure Certification Authority
* On Server Manager, select "Manage" > "Add Roles and Features"
* Select "Role-based or feature-based installation" > "next"
* Select correct destination server > "next"
* Select "Active Directory Certificate Services" > "next"
* Select "Include management tools (if applicable)" > "add features"
* On Features page, select "next"
* On AD CS page, select "next" 
* Select "Certification Authority" > "next"
* Select "Install"
* After installation, select "Configure Active Directory Certificate Services on the destination server"
* Select correct admin account > "next"
* Select "Certification Authority" > "next"
* Select "Enterprise CA" > "next"
* Select "Root CA" > "root"
* Select "Create a new private key" > "next"
* Select desired cryptographic provider, key length, and hash algorithm > "next"
* Specify the common name and distinguished name for CA > "next"
* Specify validity period > "next"
* Specify database location > "next"
* Select "Configure" > "close"
* Verify configuration by selecting "Tools" > "Certificate Authority"
  * view new CA details

#### Configure Lightweight Directory Services
* On Server Manager, select "Manage" > "Add Roles and Features"
* Select "Role-based or feature-based installation" > "next"
* Select correct destination server > "next"
* Select "Active Directory Lightweight Directory Services" > "next"
* Select ".NET Framework 3.5 Features" > "next"
* On AD LDS page, select "next"
* Select "Install"
* After installation, select "Run the Active Directory Lightweight Directory Services Setup Wizard" > "next"
* When AD LDS wizard opens, select "next"
* Select "A unique instance" > "next"
* Specify instance name and description > "next"
* Specify ports for LDAP (LDAP Port 389 | SSL Port 636) > "next"
* Select "Yes, create an application directory partition" and specify partition name > "name"
* Specify file locations > "next"
* Select "Network service account" > "next"
* When data replication warning promopt opens, select "yes"
* Select "Currently logged on user" > "next"
* On Importing LDIF Files page, select all ".LDF" files > "next"
* Verify custom selections > "next"
* Select "Finish"

### Windows 10 Workstation
#### Configure LDAP Admin Client
* Download [LDAP Admin](http://ldapadmin.org/download/ldapadmin.html)
* Run LDAPAdmin.exe 
* In LDAP Admin, select "Start" > "Connect"
* Double-click "New connection"
* Enter information for new connection
  * **USE SSL CONNECTION**
* Access AD services through connection

