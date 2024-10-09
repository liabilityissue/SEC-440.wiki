**Setting Up the U1-3 Machines**
* Start with sudo vim /etc/netplan/00-installer
* Do the below config below on u1. Change the IP to be the right ones for u2 and u3
![u1 config](https://github.com/user-attachments/assets/2c70cc0c-bcea-4b6c-9785-37b008376ba5)
* Once done _sudo netplan apply_
* Then _sudo netplan try_

**Making the Database**

_Things to do Before Starting_

* Install python on docker (sudo apt install python3 -y)
* Install docker-compose on docker (https://docs.google.com/document/d/1faMRED5CNnE5BCRU62W_D1FGNvV5CAhWtNpb2PupGac/edit?usp=sharing)

_Documentation_
* Create a directory: mkdir ./Django-MySQL/
* Enter the directory: cd Django-MySQL
* Make a new file in the directory called dockerfile: vi dockerfile configure with these settings(make sure to put FROM python:3 a line before the ENV):
