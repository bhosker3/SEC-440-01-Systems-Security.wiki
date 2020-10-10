## MariaDB Galera (01, 02, 03) Database Configuration (Ubuntu 18.04 Bionic)
* [Installation Source](https://www.digitalocean.com/community/tutorials/how-to-configure-a-galera-cluster-with-mariadb-on-ubuntu-18-04-servers)

### Network Configuration on Galera Systems
* hostnamectl set-hostname galera01-ben **(galera02-ben & galera03-ben)**
* nano /etc/netplan/50-cloud-init.yaml
  * dhcp4: false
  * addresses: [10.0.5.11/24] **(galera02-ben = 10.0.5.12/24) (galera03-ben = 10.0.5.13/24)**
  * gateway4: 10.0.5.1
  * nameservers:
    * addresses: [10.0.5.1,10.0.5.2,10.0.5.3]
* netplan apply 
<br />

### Add MariaDB Repository To All Servers
* apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
* add-apt-repository 'deb [arch=amd64] http://nyc2.mirrors.digitalocean.com/mariadb/repo/10.4/ubuntu bionic main'
<br />

### Install & Configuration of MariaDB Galera Cluster
* apt update
* apt install mariadb-server
* mysql -uroot
* _MariaDB[(none)]>_ set password = password(" _insert password_ ")
* _MariaDB[(none)]>_ quit;
* apt install rsync
* nano /etc/mysql/conf.d/galera.cnf 
* _Configuration For galera 01, 02, & 03:_
   * [mysqld]
   * binlog_format=ROW
   * default-storage-engine=innodb
   * innodb_autoinc_lock_mode=2
   * bind-address=0.0.0.0
   <br />

   * _#Galera Provider Configuration_
   * wsrep_on=ON
   * wsrep_provider=/usr/lib/galera/libgalera_smm.so
   <br />
 
   * _#Galera Cluster Configuration_
   * wsrep_cluster_name="test_cluster"
   * wsrep_cluster_address="gcomm://First_Node_IP,Second_Node_IP,Third_Node_IP"
   <br />

   * _#Galera Synchronization Configuration_
   * wsrep_sst_method=rsync
   <br />

   * _#Galera Node Configuration_
   * wsrep_node_address="This_Node_IP"
   * wsrep_node_name="This_Node_Name"

### Firewall Configuration on All Cluster Nodes 
* ufw status 
* ufw allow 3306,4567,4568,4444/tcp
* ufw 4567/udp
<br />

### Bringing Up Main Node
* galera_new_cluster 
* mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
<br />

### Bringing Up the Second/Third Node & Check Synchronization
* systemctl start mysql
* mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
<br />

### Create Synchronized Database for Cluster
* mysql -u root
* _MariaDB[(none)]>_ CREATE DATABASE SEC440;
* _MariaDB[(none)]>_ CREATE TABLE SEC440.pages (page_title VARCHAR (50));
* _MariaDB[(none)]>_ INSERT INTO SEC440.pages (page_title) VALUE ("test");
* _MariaDB[(none)]>_ quit;
<br />

### Test Database Status on Cluster Nodes 
 * mysql -u root -p -e 'SELECT * FROM SEC440.pages;'
 * _Results should display the new database on all cluster nodes_


