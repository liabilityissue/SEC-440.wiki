* High Availability load balancer software
* Used by sires like Github, Stack Overflow, Twitter, and Slack
* Servers equipped with 6-8 cores generally achieve between 200,000 and 500,000 requests per second and have no trouble saturating a 25 Gbit/s connection under Linux. 64-core ARM servers were shown to reach 2 million requests per second and 100 Gbit/s
* Keepalived relies on the well-known and widely used Linux Virtual Server kernel module, which provides layer 4 load balancing.
* Keepalived implements a set of health checkers to dynamically and adaptively maintain and manage load balanced server pools according to their health
* High availability is achieved by the virtual redundance routing protocol(VRRP)
