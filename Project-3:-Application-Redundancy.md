**Setting Up the U1-3 Machines**
* Start with sudo vim /etc/netplan/00-installer
* Do the below config below on u1. Change the IP to be the right ones for u2 and u3
![u1 config](https://github.com/user-attachments/assets/2c70cc0c-bcea-4b6c-9785-37b008376ba5)
* Once done _sudo netplan apply_
* Then _sudo netplan try_

**Making the Database**

_Things to do Before Starting_

* Install python on docker (sudo apt install python3 -y)
* Install docker-compose on docker:(https://docs.google.com/document/d/1faMRED5CNnE5BCRU62W_D1FGNvV5CAhWtNpb2PupGac/edit?usp=sharing)

_Docker Arch Linux Container Commands_
* cat /etc/lsb-release
* echo "Current Kernal is: $(uname -a)"
* docker run -it archlinux /bin/uname -a

_Documentation_
* Create a directory: mkdir ./Django-MySQL/
* Enter the directory: cd Django-MySQL
* Make a new file in the directory called dockerfile: vi dockerfile configure with these settings(make sure to put FROM python:3 a line before the ENV):

![306857386-85a86a28-6bab-4652-abc6-2e36f8ea128f](https://github.com/user-attachments/assets/457fc58d-4a67-49a9-8f46-52ea7dd716f6)

* Make a new file in the directory called requirements: vi requirements.txt configure with these settings:

![306863920-c306af0b-2e8c-4264-9e92-d2c91e3f1b6a](https://github.com/user-attachments/assets/ee9ebb4e-16fc-4fc5-b1f8-5308f6c9c8c6)

* Make a new file in the directory called docker-compose.yml: vi docker-compose.yml configure with these settings:

![docker settings](https://github.com/user-attachments/assets/67883dd1-06b0-49fe-a181-1c84f7ce1042)
* Make sure everything is saved and use the command systemctl reboot to refresh the system
* Go back to your django file by: cd django-mysql
* Turn docker-compose on by: docker-compose up
* Verify it's on: docker ps
* To turn off: docker-compose stop
* To run the manage.py file on the django container: docker-compose run --rm web python manage.py migrate