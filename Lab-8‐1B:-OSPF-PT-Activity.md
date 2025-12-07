In this individual lab, you will configure OSPF for a small enterprise with 4 routers.

<img width="438" height="328" alt="image" src="https://github.com/user-attachments/assets/10c90352-24ca-48f5-9ef0-7b8ff38e1a2e" />

Use the following table for IP addressing of your devices and networks. X is the number of your birthdate.

Network Name | Network Address | Subnet Mask | Default Gateway | Router acting as Gateway
-- | -- | -- | -- | --
Border-to-Data Center | 10.**27**.1.0 | 255.255.255.248 | 10.**27**.1.1 | Border
East-Router2 to Data Center | 10.**27**.1.20 | 255.255.255.252 | 10.**27**.1.21 | East-Router
DataCenter-to WestRouter4 | 10.**27**.1.32 | 255.255.255.252 | 10.**27**.1.33 | Data Center-Router
East | 10.**27**.20.0 | 255.255.255.0 | 10.**27**.20.1 | East-Router
West | 10.**27**.40.0 | 255.255.255.0 | 10.**27**.40.1 | West-Router

1. Use IP info above to configure the network (this means assigning IP addresses to the appropriate router interfaces)

NOTE/Tips: The router-to-router subnets only have two addresses (/30) - the "router acting as gateway" gets the first useable address - and the other router on that network gets the next (only other) useable address.  

2. Add your name as part of the hostname on each router (e.g. hostname Adam-EastRouter2)

This is required to demonstrate it is your own PT file in the screenshots

3. Assign ip to the East and West PC's from the appropriate network

4. Configure OSPF on all the routers: 

    Create OSPF instance (router ospf instance_number)  [1 is fine]
    Tell it to advertise on Area 0 all its (the router you are on) directly connected networks 
        #(config-router) network network_address wildcard_mask area 0

### Border-Router
```
router ospf 1
network 10.27.1.0 0.0.0.7 area 0
```

### Datacenter-Router
```
router ospf 1
network 10.27.1.0 0.0.0.7 area 0
network 10.27.1.20 0.0.0.3 area 0
network 10.27.1.32 0.0.0.3 area 0
```

### East-Router
```
router ospf 1
network 10.27.1.20 0.0.0.3 area 0
network 10.27.20.0 0.0.0.255 area 0
```

### West-Router
```
router ospf 1
network 10.27.1.32 0.0.0.3 area 0
network 10.27.40.0 0.0.0.255 area 0
```

5. Goal is to have East PC Ping West PC 

6. Submit Screenshots:

* Successful ping of East and West PC
<img width="549" height="49" alt="image" src="https://github.com/user-attachments/assets/4ee7e082-4869-4114-9cde-8a307dddb446" />

* Output of "sh ip route" on Data Center Router (this should show that all of the networks are in the table, with East and West acquired through OSPF)
<img width="568" height="312" alt="image" src="https://github.com/user-attachments/assets/f4afa763-6592-49d6-86bd-cced5e14ce7e" />

* Output of "sh ip route" on East Router
<img width="590" height="288" alt="image" src="https://github.com/user-attachments/assets/f3f49c6f-add2-4c7b-a01c-33fd08b27eff" />

* Output of "sh ip route" on West Router
<img width="572" height="282" alt="image" src="https://github.com/user-attachments/assets/ce97a126-e9f4-4818-bf98-5dd0dc5a7c3e" />

---
## Packet Tracer File

**[NET-330-Lab-OSPF-Starter-1.pkt](https://github.com/seraphimgerber/NET-330-01-Network-Design/blob/main/Week%208/NET-330-Lab-OSPF-Starter-1.pkt)**