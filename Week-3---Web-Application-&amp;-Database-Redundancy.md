## MariaDB Galera (01, 02, 03) Database Configuration (Ubuntu 18.04 Bionic)
* [Installation Source](https://www.digitalocean.com/community/tutorials/how-to-configure-a-galera-cluster-with-mariadb-on-ubuntu-18-04-servers)

* hostnamectl set-hostname galera01-ben **(galera02-ben & galera03-ben)
* nano /etc/netplan/50-cloud-init.yaml
  * dhcp4: false
  * addresses: [10.0.5.11/24] **(galera02-ben = 10.0.5.12/24) (galera03-ben = 10.0.5.13/24)**
  * gateway4: 10.0.5.1
  * nameservers:
    * addresses: [10.0.5.1,10.0.5.2,10.0.5.3]
* netplan apply 
<br />

* apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
* add-apt-repository 'deb [arch=amd64] http://nyc2.mirrors.digitalocean.com/mariadb/repo/10.4/ubuntu bionic main'
* apt update
* apt install mariadb-server
* mysql -uroot
* _MariaDB[(none)]>_ set password = password(" _insert password_ ")
* _MariaDB[(none)]>_ quit;
* apt install rsync
* nano /etc/mysql/conf.d/galera.cnf 
* _Configuration Below:_
   * [mysqld]
   * binlog_format=ROW
   * default-storage-engine=innodb
   * innodb_autoinc_lock_mode=2
   * bind-address=0.0.0.0
<br />

   * _Galera Provider Configuration_
   * wsrep_on=ON
   * wsrep_provider=/usr/lib/galera/libgalera_smm.so
<br />

   * _Galera Cluster Configuration_
   * wsrep_cluster_name="test_cluster"
   * wsrep_cluster_address="gcomm://First_Node_IP,Second_Node_IP,Third_Node_IP"
<br />

   * _Galera Synchronization Configuration_
   * wsrep_sst_method=rsync
<br />

   * _Galera Node Configuration_
   * wsrep_node_address="This_Node_IP"
   * wsrep_node_name="This_Node_Name"


