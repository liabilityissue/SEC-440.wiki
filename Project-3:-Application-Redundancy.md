**Setting Up the U1-3 Machines**
* Start with sudo vim /etc/netplan/00-installer
* Do the below config below on u1. Change the IP to be the right ones for u2 and u3
![u1 config](https://github.com/user-attachments/assets/2c70cc0c-bcea-4b6c-9785-37b008376ba5)
* Once done _sudo netplan apply_
* Then _sudo netplan try_

**Making the Database**
_Installing mariadb_
* sudo apt install mariadb-server
* To start configuration stop mariad by doing: sudo systemctl stop mariadb
* sudo nano /etc/mysql/mariadb.conf.d/60-galera.cnf to configure as galera
* ![galera](https://github.com/user-attachments/assets/a3f6e52a-4a40-48c6-8326-4d854a159417)
* make changes to the 50-server to set bind address
* sudo ufw allow 3306,4444,4567,4568/tcp
* sudo ufw allow 4567/udp
* sudo ufw enable
* run sudo galera_new_cluster
* sudo systemctl start MariaDB

_Web01-02 php install_
* sudo yum install php
* sudo yum install php-mysqlnd
* sudo systemctl restart httpd.service
* sudo yum install mariadb