For this lab, we will be working with the scenario below:

<img width="782" height="336" alt="image" src="https://github.com/user-attachments/assets/6b5b0d9f-a964-4cd2-b9c4-32eeac14dfd1" />

Goal: Successfully ping between an IPv6 host at Champlain and an IPv6 Host at Middlebury

Guidelines:

2620:E4:C000::/64 assigned prefix to Champlain College
2001:1890:139D::/64 assigned prefix to Middlebury College
1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.
 

Step I: Configure the Champlain College Router

* Assign a General Prefix for the internal Champlain network.
* From config mode: "ipv6 general-prefix champ-pre ipv6_prefix_for_champlain"
* In the above command,"champ-pre" can be any word, it basically names the prefix so you can refer to it later
* The "ipv6_prefix_for_champlain" is in the format x:x:x:x::/64 using the address assigned above
* Configure FastEthernet 0/1 with an IP address using the named general prefix
* config interface fastethernet0/1
* We can assign an ip using the named prefix so we do not need to re-type
* e.g. "ipv6 address 2620:E4:C000::1/64"
* This will give the interface the ip v6 address 2620:e4:c000:0:0:0:0:1 or 2620:e4:c000::1
* Enable IPv6 local routing
* Cisco will not route IPv6 between directly connected interfaces by default - like it does with IPv4
* use command "ipv6 unicast-routing" from global config mode
* Make sure FastEthernet 0/1 is not shutdown

Step II: config Champlain Host using SLAAC

* SLAAC is a service that host can use to auto-assign an IP address based on the local routers prefix and the hosts MAC address
* On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configration
* You should see the IP address populate starting with 2620:e4:c000......
* From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed

Step III: Repeat Steps I and II for Middlebury

* Perform the same steps for Middlebury but make sure to update the IPv6 networks/prefixes for Middlebury

Step IV: Configure VTEL Router

* Enable ipv6 unicast-routing as you did with Champlain and Middlebury
* Assign an IP address to F0/0 using the "eui" shortcut.  This essentially sets the prefix and then uses that MAC address for the host portion.  This is similar to auto-config but is used on the router itself
* e.g. On interface FastEthernet 0/0: ipv6 address x.x.x.x::/64 eui-64  where x's are the VTEL prefix
* Make sure interface is not shutdown
* Exit config mode and run "show ipv6 interface brief" to see that an IPv6 address is assigned

Step V: Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses

* On both routers, for FastEthernet 0/0, set the ipv6 address to autoconfigure:
* ipv6 address autoconfig
* Make sure interfaces are not shutdown
* Use show ipv6 interface brief to make sure they have addresses on the VTEL network
* Ping among the router VTEL addresses to ensure connectivity

Step VI: Configure IPv6 RIP so that the Routes are Broadcast

* On all 3 routers - and each interface using IPv6 - enable RIP with a process number.
* From interface config mode "ipv6 rip processx enable" in which x can be any number but "1" is common.
* Exit config mode: run the show ipv6 route command and you should see all of the networks on each of the routers
* You should now be able to ping Champlain Host to Middlebury Host!

## CC-R Router
```
ipv6 general-prefix champ-pre 2620:E4:C000::/64

interface fastethernet 0/1
ipv6 address 2620:E4:C000::1/64
no shutdown
exit

ipv6 unicast-routing
exit
```

## MC-R Router
```
ipv6 general-prefix midd-pre 2001:1890:139D::/64

interface fastethernet 0/1
ipv6 address 2001:1890:139D::1/64
no shutdown
exit

ipv6 unicast-routing
exit
```

## VTEL ISP Router
```
ipv6 unicast-routing

interface fastethernet 0/0
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
exit

exit
show ipv6 interface brief
```

## CC-R Router
```
interface fastethernet 0/0
ipv6 address autoconfig
no shutdown
exit
exit
show ipv6 interface brief
```

## MC-R Router
```
configure terminal
interface fastethernet 0/0
ipv6 address autoconfig
no shutdown
exit
exit
show ipv6 interface brief
```

## All 3 Routers
```
conf t
interface fastethernet 0/0
ipv6 rip 1 enable
exit
interface fastethernet 0/1
ipv6 rip 1 enable
exit
exit
show ipv6 route
```

Submit:

Screenshots of output from "show ipv6 route" command on all 3 routers

<img width="541" height="226" alt="image" src="https://github.com/user-attachments/assets/9982ad97-42f7-47a5-aae6-9a64ca929f1f" />

<img width="541" height="282" alt="image" src="https://github.com/user-attachments/assets/eec2e2f3-6d99-4faa-84f1-3726db528754" />

<img width="528" height="305" alt="image" src="https://github.com/user-attachments/assets/4fd2dc3e-dbcf-4fe5-b579-cd8f0254bc47" />

Screenshot of successful ping using ipv6 address between Champlain and Middlebury hosts

<img width="1391" height="370" alt="image" src="https://github.com/user-attachments/assets/7fc3c166-b20f-4f14-9040-67ade0946033" />

---
## Packet Tracer File

**[NET-330-intro-to_IPv6.pkt](https://github.com/seraphimgerber/NET-330-01-Network-Design/blob/main/Week%2012/NET-330-intro-to_IPv6.pkt)**