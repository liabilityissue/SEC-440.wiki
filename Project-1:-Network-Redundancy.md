**Requirements:**

_Configure and Network the following systems._
* vyos1
* vyos2
* xubuntu-wan
* xubuntu-lan
* web01
* Redundant WAN and LAN
* The WAN interface on vyos1 and vyos2 should be redundant so that addressing a single IP address will route to whichever vyos router is currently active.
* Your redundant WAN interface should be configured to port forward
* http to web01 on the LAN.
* ssh to web01 on the LAN, this should also be augmented with MFA and root SSH disabled.
* Your LAN based systems should also have a redundant default gateway of 10.0.5.1 where either of the two routers providing gateway services can be taken offline without an interruption in service.
* No vyos firewall zones or rules are required for Project 1.

**Setting up vyos01 and vyos02**

_Cabling_
* 3 network adaptors
* First adaptor: SEC-440-01-WAN
* Second adaptor: SEC-440-01-LAN-julia.light
* Third adaptor:SEC-440-01-OPT-julia.light

_Commands(switch x to numbers you need)_
* config
* show configuration
* set interfaces ethernet ethx address x.x.x.x/x
* set protocols static route x.x.x.x/x next-hop x.x.x.x
* set service dns forwarding listen-address x.x.x.x
* set nat source rule 10 outbound-interface 'eth0'
* set nat source rule 10 source address '0.0.0.0/0'
* set nat source rule 10 translation address 'masquerade'
* set service dns forwarding allow-from x.x.x.x/x
* set nat destination rule 20 port 80
* set nat destination rule 20 inbound-interface eth0
* set nat destination rule 20 translation address x.x.x.x
* set nat destination rule 20 protocol tcp
* set nat destination rule 30 port 22
* set nat destination rule 30 translation address x.x.x.x
* set nat destination rule 30inbound interface eth0
* commit(do right after each command above)
* save(do right after each command above)

**Setting up web01**

_Cabling_
* 3 network adaptors
* First adaptor: SEC-440-01-WAN
* Second adaptor: SEC-440-01-LAN-julia.light
* Third adaptor:SEC-440-01-OPT-julia.light

_Commands_
* nmtui
* Press enter for edit a connection
* Stay in the ens network and use arrows to go to edit
* Enter IP addresses
* systemctl reboot

_Setting Up 2fa_
* sudo yum search epel
* sudo yum install epel-release
* sudo yum install google-authenticator qrencode-libs
* yum install google-authenticator
* Use QR code and answer questions
* sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
* sudo nano /etc/pam.d/sshd
* Add this to the bottom of the file "auth required pam_google_authenticator.so"
* sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
* sudo nano /etc/ssh/sshd_config
* Change the "ChallengeResponseAuthentication from no to yes

**Setting up xubuntu-lan and xubuntu-wan**

_Cabling_
* 3 network adaptors
* First adaptor: SEC-440-01-WAN
* Second adaptor: SEC-440-01-LAN-julia.light
* Third adaptor:SEC-440-01-OPT-julia.light

_SetUp_
* In the upper right hand corner to the left of the bell you will see a network symbol press that
* Press edit connections
* Go through each connection and press IPv4 settings tab
* Add Ip address, netmask and gateway
* **IMPORTANT IN THE FIRST WIRED CONNECTION ADD DNS SERVER**

**Reflection**

Somethings were interesting to try to figure out because I am taking two of the pre-reqs at the same time but I was able to figure some of the things out. The biggest thing was setting up vyos was fun and hard to set up because I haven't done it before. Once I learned the commands it was easy to set up. Some things I have had to try to figure out but if I can't figure it out Ali has pointed me in the right direction.

**Video**
* https://drive.google.com/file/d/1uFBIneOP3W7qFmUMfHcBv6lXIfHnHo--/view?usp=sharing