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
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set service dns forwarding listen-address 10.0.5.2
* set service dns forwarding allow-from 10.0.5.0/24
* commit(do right after each command above)
* save(do right after each command above)

**Setting up xubuntu machines**

_Cabling_
