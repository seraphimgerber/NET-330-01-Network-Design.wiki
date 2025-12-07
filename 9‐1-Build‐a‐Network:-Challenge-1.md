For this Activity you will be configuring a network in Packet Tracer.

Foster 202 Co. has a main office in Burlington and a smaller office in Montreal.  They are connected by a T1 Serial link.

<img width="790" height="440" alt="image" src="https://github.com/user-attachments/assets/b11cafef-9523-4aef-b7b0-9fa60837cd71" />

Lab 1 Goals:

Using the Starter File:
1. Only configure Foster 202 Co. Network - ISP's and Remote Sites are the next lab (Challenge 2)
2. Configure Interfaces 
3. Configure BTV Multi-Layer Switch VLANs 
4. Set up OSPF Routing
5. Ping successfully among BTV-User, BTV-DC, and MTL networks

Recommended Steps and Hints

1. Configuring Interfaces

* Montreal is the simpler site, so start there
* The Montreal Switch is layer 2 only and needs no config
* Configure connected interfaces and make sure they can ping each other - don't worry about routing yet
* The BTV-DIST-MultiLayer Switch is the only device using VLANs!
* Remember - on multi-layer switches, the IP is assigned to the VLAN not the interface
* Ports need to be assigned to the correct vlan
* make sure you are able to ping adjacent interfaces before moving on
2. Configuring Routing

* We are using OSPF to build routing tables - no static routes are needed
* Remember - routing configuration is a multi-step process
* Turn on routing (multi-layer switches only)
* Create ospf instance
* Configure instance to advertise all directly connected networks
* OSPF config uses wildcard notation for subnet masks
* All laptops should be able to ping each other

Submit:

Screenshot of  "sh ip route" on BTV-Router
Screenshot of "sh ip route" on MTL-Router
Screenshot of User Laptop pinging Montreal Laptop