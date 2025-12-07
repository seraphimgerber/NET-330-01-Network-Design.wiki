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

## MTL-Router
```
enable
conf t

interface Serial0/1/0
 ip address 172.16.0.2 255.255.255.252
 no shutdown

interface FastEthernet0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown

router ospf 1
 network 172.16.0.0 0.0.0.3 area 202
 network 172.16.20.0 0.0.0.255 area 202
```

## BTV-Router
```
enable
conf t

interface FastEthernet0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown

interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown

interface Serial0/1/0
 ip address 172.16.0.1 255.255.255.252
 clock rate 64000
 no shutdown

router ospf 1
 network 172.16.10.0 0.0.0.255 area 202
 network 172.16.0.0 0.0.0.3 area 202
 default-information originate

router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1

ip route 0.0.0.0 0.0.0.0 192.168.2.1
```

## 3550-BTV-DIST-Multi-Layer Switch
```
enable
conf t

ip routing

vlan 5
 name Users
vlan 6
 name DataCenter

interface Vlan5
 ip address 172.16.5.1 255.255.255.0
 no shutdown

interface Vlan6
 ip address 172.16.6.1 255.255.255.0
 no shutdown

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 5
 no shutdown

interface FastEthernet0/6
 switchport mode access
 switchport access vlan 6
 no shutdown

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown

vlan 10
 name BTV-Router-Connection

interface Vlan10
 ip address 172.16.10.2 255.255.255.0
 no shutdown

router ospf 1
 network 172.16.5.0 0.0.0.255 area 202
 network 172.16.6.0 0.0.0.255 area 202
 network 172.16.10.0 0.0.0.255 area 202
```

Submit:

Screenshot of  "sh ip route" on BTV-Router

<img width="573" height="270" alt="image" src="https://github.com/user-attachments/assets/4a02e586-08b1-4a7f-a0ee-9785f90c8c9e" />

Screenshot of "sh ip route" on MTL-Router

<img width="574" height="269" alt="image" src="https://github.com/user-attachments/assets/10efdfea-8da1-4f59-aa0e-5ba9bcdf674d" />

Screenshot of User Laptop pinging Montreal Laptop

<img width="543" height="47" alt="image" src="https://github.com/user-attachments/assets/4d5e147d-65c0-40cc-ae03-d5262f012027" />

---
## Packet Tracer File

**[Build-a-Net-with-BGP-Challenge-1.pkt](https://github.com/seraphimgerber/NET-330-01-Network-Design/blob/main/Week%209/Build-a-Net-with-BGP-Challenge-1.pkt)**