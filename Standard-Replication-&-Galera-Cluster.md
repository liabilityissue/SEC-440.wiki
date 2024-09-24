**Introduction**
* Standard Replication 
> 1. Purpose & Advantages 
> 1. Standard Replication 
> 1. Layout Configuring Replication

* Galera Cluster
> 1. Galera Basics 
> 1. Configuring Galera 
> 1. Deploying a Cluster

**Purpose and Advantages of Replication**
* Standard Replication for Maintenance
> * Back-Ups
1. > Continuous — Never Old; Always Current
1. > Without Locking Tables — No Performance Drain
* Upgrades & Schema Changes
> 1. Set Slave to Read-Only Make Slave Master
> 1. Redirect Traﬃc away from Master to Slave — New Master
> 1. Apply Changes to Original Master Redirect Traﬃc back to Master

**Standard Replication for High Availability**
* Master Fails
> 1. Network Outage
> 1. Physical Problems
* Swappable Database Servers
> 1. Redirect traffic to slave

**Replication for Load Balancing**
* Distribute Read Traffic
> 1. Move Slow, Heavy Queries to Slave
* Redirect for Maintenance
> 1. Take Slave Off-line for Back-ups
> 1. Direct away from Failed Servers
> 1. Redirect Traffic while Upgrading