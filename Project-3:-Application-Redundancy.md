**Setting Up the U1-3 Machines**
* Start with sudo vim /etc/netplan/00-installer
* Do the below config below on u1. Change the IP to be the right ones for u2 and u3
![u1 config](https://github.com/user-attachments/assets/2c70cc0c-bcea-4b6c-9785-37b008376ba5)
* Once done _sudo netplan apply_
* Then _sudo netplan try_