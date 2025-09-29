## Lab 5-1: Small Enterprise-Class Lab

For this lab - you will design and build a small enterprise network (in Packet Tracer) for a community healthcare facility.

Pre-Lab: 

1. Open Packet Tracer and go to - Options - Preferences - Miscellaneous
2. Set Auto File Backup Interval to 1 minute
3. Save your workspace as NET-330-Lab-5-1-name
4. You need to save the file before auto backup starts working

### 1. Network Design

| Name | Network Address | Subnet Mask | VLAN ID | Host Ranges | Default Gateway | DHCP Pool |
| - | - | - | - | - | - | - |
| Default | 10.27.1.0/24 | 255.255.255.0 | 1 | 10.27.1.1-10.27.1.254 | 10.27.1.1 | 10.27.1.50 - 10.27.1.200 |
| Clinic | 10.27.10.0/23 | 255.255.254.0 | 10 | 10.27.10.1-10.27.11.254 | 10.27.10.1 | 10.27.10.50 | 10.27.11.200 |
| Visitor | 10.27.20.0/23 | 255.255.254.0 | 20 | 10.27.20.1-10.27.21.254 | 10.27.20.1 | 10.27.20.50-10.27.21.200 |
| Office | 10.27.30.0/23 | 255.255.254.0 | 30 | 10.27.30.1-10.27.31.254 | 10.27.30.1 | 10.27.30.50-10.27.31.200 |
| Counseling | 10.27.40.0/24 | 255.255.255.0 | 40 | 10.27.40.1-10.27.40.254 | 10.27.40.1 | 10.27.40.50-10.27.40.200 |

### 2. Cisco Packet Tracer Design

<img width="1260" height="669" alt="image" src="https://github.com/user-attachments/assets/862f79aa-a341-4685-b15f-102a1dadf0cc" />

### 3. Build

1. Hospital Router 
* Enable Routing
    * enable
    * conf t
    * ip routing
* Add VLANs to Router
    * vlan 10
    * name Clinic
    * vlan 20
    * name Visitor
    * vlan 30
    * name Office
    * vlan 40
    * name Counseling
* Add IP addresses to VLAN interfaces
    * interface vlan 1
    * ip address 10.27.1.1 255.255.255.0
    * no shutdown
    * interface vlan 10 
    * ip address 10.27.10.1 255.255.254.0
    * interface vlan 20
    * ip address 10.27.20.1 255.255.254.0
    * interface vlan 30
    * ip address 10.27.30.1 255.255.254.0
    * interface vlan 40
    * ip address 10.27.40.1 255.255.255.0
* Configure trunk ports to connect to core switches
    * interface FastEthernet0/1
    * switchport trunk encapsulation dot1q
    * switchport mode trunk
    * switchport trunk allowed vlan 10,20,40
    * interface FastEthernet0/2
    * switchport trunk encapsulation dot1q
    * switchport mode trunk
    * switchport trunk allowed vlan 10,20,40
    * interface FastEthernet0/3
    * switchport trunk encapsulation dot1q
    * switchport mode trunk
    * switchport trunk allowed vlan 1
    * copy run start

2. North-Core Switch
* Add VLANs
    * enable
    * conf t
    * vlan 10
    * name Clinic
    * vlan 20
    * name Visitor
    * vlan 30
    * name Office
    * vlan 40
    * name Counseling
* Configure trunk ports to connect router and edge switch
    * interface FastEthernet0/1
    * switchport mode trunk
    * switchport trunk allowed vlan 10,20,30,40
    * copy run start

3. North Wing Switch
* Assign 6 ports to Clinic
* Assign 4 ports to Visitor
* Assign ports to Office
* Configure trunk port to connect core switch

4. Data-Center-Core Switch
* Only uses VLAN 1
* Connect Data-Center-Core to Router

5. DHCP Server
* Assign DHCP server proper address
* Create DHCP pools for the client VLANs
* Remember to turn DHCP Service "On" in the PT services window
* Connect server to Data Center Core switch

6. North Wing Edge Clients
* You should now have DHCP working so it should be easy
* Make sure connecting to the correct ports for the VLAN

7. DNS Server
* Assign appropriate IP address to the DNS server
* Connect to Data-Center-Core
* Enable DNS services
* Create A Records for your two servers:
    * ns.station-number-word.com (e.g. ns.twelve.com)
    * dhcp.station-number-word.com (e.g. dhcp.twelve.com)
* Update DHCP server to assign DNS server to clients
