##  Lab 8-1B: OSPF PT Activity 

In this individual lab, you will configure OSPF for a small enterprise with 4 routers.

1. Use IP info above to configure the network (this means assigning IP addresses to the appropriate router interfaces)

NOTE/Tips: The router-to-router subnets only have two addresses (/30) - the "router acting as gateway" gets the first useable address - and the other router on that network gets the next (only other) useable address.  

2. Add your name as part of the hostname on each router (e.g. hostname Adam-EastRouter2)

This is required to demonstrate it is your own PT file in the screenshots

3. Assign ip to the East and West PC's from the appropriate network

4. Configure OSPF on all the routers: 

    Create OSPF instance (router ospf instance_number)  [1 is fine]
    Tell it to advertise on Area 0 all its (the router you are on) directly connected networks 
        #(config-router) network network_address wildcard_mask area 0

5. Goal is to have East PC Ping West PC 

