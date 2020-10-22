### Description
This lab was completed using an AWS Ubuntu 20.04.1 LTS Server running a WordPress site, behind the scenes is a MySQL database. SSL was being used with this site to make it more secure. Along with these configurations, the site also features multiple login methods: standard WordPress authentication, Google authentication, and LinkedIn authentication. 

### Ubuntu 20.02.1 Configuration
Install Apache, PHP, and MySQL
* apt update
* apt install apache2 php libapache2-mod-php mariadb-server mariadb-client php-mysql

**Configure MySQL**
* mysql_secure_installation

**Create Database for WordPress**
* mysql
* CREATE DATABASE wordpress_db;
* CREATE USER 'wordpress_user'@'localhost' IDENTIFIED BY 'my_password';
* GRANT ALL PRIVILEGES ON wordpress_db.* to wordpress_user@'localhost';
* FLUSH PRIVILEGES;
* exit

**Configure Apache**
* cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/wordpress.conf
* nano /etc/apache2/sites-available/wordpress.conf
  * DocumentRoot /var/www/wordpress
  * ServerName localhost
* a2ensite wordpress.conf
* a2dissite 000-default.conf
* systemctl reload apache2

**Download and Install WordPress**
* wget -O /tmp/wordpress.tar.gz https://wordpress.org/latest.tar.gz
* tar -xzvf /tmp/wordpress.tar.gz -C /var/www
* chown -R www-data.www-data /var/www/wordpress

**_Visit localhost page on a browser to configure WordPress_**

**SSL Configuration**
* openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt
* nano /etc/apache2/sites-available/default-ssl.conf
  * DocumentRoot /var/www/wordpress
  * SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
  * SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
* a2enmod SSL
* systemctl restart apache2
* a2ensite default-ssl
* systemctl reload apache2

### WordPress Single Sign-On Configuration
* Visit MiniOrange Website for WordPress Login Methods
* This project uses the _Social Login, Social Sharing Widget_
  * https://plugins.miniorange.com/step-by-step-guide-for-wordpress-social-login-social-sharing

* _From WordPress Dashboard_
* Click on **Plugins -> Add New** on the left panel of dashboard
* Search for WordPress Social Login
* Install the widget
* Activate Social Login, Social Sharing
* Click on **miniOrange Social Login, Sharing -> Social Login** tab on the left panel of dashboard
* Activate different login methods by flipping the switch on the method's tile
* Log out 
* Log in using the new authentication methods

