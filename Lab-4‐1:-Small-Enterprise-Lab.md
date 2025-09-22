## Lab 4-1: Small Enterprise Lab

Lab Goals: Build the following in Cisco Packet Tracer
<img width="788" height="469" alt="image" src="https://github.com/user-attachments/assets/fea48ac6-ec93-40ac-8ea8-b90bd6fac60e" />

### VLAN Assignments

| VLAN Name | VLAN # | Net/Mask | Default Gateway |
|-----------|--------|----------|-----------------|
| **West Clinic** | 100 | 192.168.10.0/24 | 192.168.10.1 |
| **West Admin** | 110 | 192.168.11.0/24 | 192.168.11.1 |
| **Central Clinic** | 200 | 192.168.20.0/24 | 192.168.20.1 |
| **Central Admin** | 210 | 192.168.21.0/24 | 192.168.21.1 |
| **East Clinic** | 300 | 192.168.30.0/24 | 192.168.30.1 |
| **East Admin** | 310 | 192.168.31.0/24 | 192.168.31.1 |
| **Backbone (future)** | 50 | 192.168.50.0/24 | |

### Steps
1. Configure your group’s MLS (MultiLayer Switch)
2. Set hostname to proper name (e.g. “hostname West-MLS”)
3. Needs layer 3
	ip routing
4. Define appropriate VLANs (no GUI - so need to do from CLI)
5. Create appropriate VLAN interfaces to act as the default gateway for the Distribution Area VLANs
	interface vlan 100
        ip address 192.168.10.1 255.255.255.0
        no shutdown
        exit
6. Configure trunk ports to the edge switches
7. Before setting switchport trunk mode, you need to configure the “encapsulation” 
8. On each trunk port, “switchport trunk encapsulation dot1q”
9. This defines how the packets are “tagged”
	switchport trunk encapsulation dot1q
        switchport mode trunk
        switchport trunk allowed vlan 10,20
        no shutdown
        exit
10. Save Configuration
11. Configure North and South edge switches
12. Set hostname to proper name (e.g. “hostname North-West-Wing-SW”)
13. Define appropriate VLANs
14. Assign access ports so that there are interfaces for both VLANs on switch
15. Configure Trunk Ports
16. Save Configuration
17. Attach PC’s to edge switches
18. Set the proper IP and Subnet Mask
