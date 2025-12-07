This lab is an extension from Challenge 1.  The goal is to use BGP to extend network connectivity to a Partner Network and a Customer Network

The goal - build the following

<img width="806" height="438" alt="image" src="https://github.com/user-attachments/assets/e17a04fd-456c-42ed-800a-0d67f456e88a" />

Guidelines:

To do this - some additional work needs to be done on BTV Router
* Set default route 0.0.0.0 0.0.0.0 to 192.168.2.1 (ISP) 
* Use "default-information originate" in OSPF config to send default route to other routers in the area
* Use "redistribute ospf 1" in BGP config to advertise all of the Foster 202 Co routes
OSPF for routing within Foster 202 Co
BGP routing for ISPs, Partner, Customer and external Foster 202
* Define router instance
* router bgp AS_Number_for_Router
* Identify peers 
* (config-router) neighbor ip_of_peer remote-as as-number_of_peer
* Advertise Networks within that AS
* Example: (config-router) network 10.10.52.0 mask 255.255.255.0
* 192.168.1.0/30 and 192.168.2.0/30 are in AS 1010
* 192.168.3.0/30 and 192.168.4.0/30 are in AS 2054
Other than the default route on BTV router, no static routes should be used

## BTV-Router 
```
enable
conf t

ip route 0.0.0.0 0.0.0.0 192.168.2.1

router ospf 1
 default-information originate

router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
```

## Vermont ISP Router
```
enable
conf t

interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown

router bgp 1010
 neighbor 192.168.2.2 remote-as 3033
 neighbor 192.168.1.2 remote-as 2054
 network 192.168.2.0 mask 255.255.255.252
 network 192.168.1.0 mask 255.255.255.252
```

## Pacific ISP Router
```
enable
configure t

interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown

interface Serial0/1/0
 ip address 192.168.4.1 255.255.255.252
 clock rate 2000000
 no shutdown

router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
```

## Partner Co Router
```
enable
configure t

interface FastEthernet0/0
 ip address 192.168.3.2 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 10.15.6.1 255.255.255.0
 no shutdown

router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
 network 192.168.3.0 mask 255.255.255.252
```

## Customer Co Router
```
enable
configure t

interface FastEthernet0/0
 ip address 10.200.24.1 255.255.255.0
 no shutdown

interface Serial0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown

router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 192.168.4.0 mask 255.255.255.252
 network 10.200.24.0 mask 255.255.255.0
```

Submit: 

Screenshot of "sh ip route" on Pacific ISP


Screenshot of "sh ip route" on Vermont ISP

<img width="573" height="425" alt="image" src="https://github.com/user-attachments/assets/c54cd2ec-b8c6-49cf-864c-b895affd74ad" />

Screenshot of "sh ip route" on BTV-Router

<img width="574" height="435" alt="image" src="https://github.com/user-attachments/assets/b64ba8cb-cf2e-4b79-9c0d-8f1c670abc1c" />

Screenshot of Customer PC pinging Data-Center Station

<img width="540" height="61" alt="image" src="https://github.com/user-attachments/assets/dc49a4cb-1223-432b-a47b-16399551290e" />

---
## Packet Tracer File

**[Build-a-Net-with-BGP-Challenge-2.pkt](https://github.com/seraphimgerber/NET-330-01-Network-Design/blob/main/Week%209/Build-a-Net-with-BGP-Challenge-2.pkt)**