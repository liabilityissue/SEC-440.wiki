**Requirements**
* Load balancers. Place on the OPT network with traffic routed to the appropriate web resource on the LAN.
* HAproxy is the preferred choice - but you can choose something else if you prefer
* Remember - you will need to set up VRRP for OPT - as well as configure port forwarding rules for access from WAN to the load balancer(s)
* web01 and web02 should have an index page that proclaims their hostname (example web01-hermoine, web02-hermione)
* Web traffic from WAN should point to either web01 or web02.  If one of these servers goes down, the traffic should be routed to the other. 
*  (HINT: that is what the load balancers are used for!)
* If one of your load balancers fails, service should not be interrupted but rather seamlessly move to the other load balancer
* In other words, your load balancers should be a high availability pair. The preferred way to do that is to implement VRRP directly on the HAProxy servers (Hint: The is what the Linux service “keepalived” does)

**Testing**
* On xubuntu-wan, curl your vyos virtual IP address. This should take you to the active web server via a fully redundant link.
* Bring down the active router
* Repeat the curl test
* Bring down the active web server
* Repeat the curl test
* Bring down the active proxy server
* Repeat the curl test

**Project Plan**
* I plan on starting with updating the vyos machines then moving to ha 1 and ha 2 machines to set them up. Then finishing the web machines.

**ha1 and ha2 setup**
* enter the command: sudo vi /etc/netplan/00-installer-config.yaml
* enter the following config for ha1 and for ha2 change the .11 to a .12:

![ha config](https://github.com/user-attachments/assets/193b3af6-8187-49ad-8178-5145ff710c5b)

* After making the changes use the following commands:
> sudo netplan apply

> sudo netplan try then press enter

**haproxy on ha1 and ha2**
* Install HAProxy: apt install haproxy

* HAProxy Config: (/etc/haproxy/haproxy.cfg)

* Frontend Config:
