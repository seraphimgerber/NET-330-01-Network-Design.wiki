## Lab 2-1: Subnet Design

Class lab to Design Network for a School and Build in Packet Tracer.

### 0. Design Addressing

For this lab, your assigned network is:

10.27.0.0/16 

| VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router address |
| -- | -- | -- | -- | -- | -- |
| 1 | Management | 250 | 10.27.10.0/24 | 255.255.255.0 | 10.27.10.1 |
| 100 | FacStaff | 200 | 10.27.11.0/24 | 255.255.255.0 | 10.27.11.1 |
| 110 | Student | 450 | 10.27.8.0/23 | 255.255.254.0 | 10.27.8.1 | 
| 130 | StuLab1 | 35 | 10.27.12.0/26 | 255.255.255.192 | 10.27.12.1 | 
| 140 | StuLab2 | 35 | 10.27.12.64/26 | 255.255.255.192 | 10.27.12.65 |
| 200 | StuWireless | 900 | 10.27.0.0/22 | 255.255.252.0 | 10.27.0.1 |
| 210 | FSWireless | 650 | 10.27.4.0/22 | 255.255.252.0 | 10.27.4.1 |

### 1. Edge Configuration - use the following guidelines:

Configure Edge Switches
* Add vlans to the vlan database
    * 100 and 110 to all
    * 130 (Lab1) in East-02 switch only
    * 140 (Lab2) in West-02 switch only
* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
* All edge switches assigned VLAN 110 (Student) on ports 13-20
* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24
    * Use commands _(config)interface range FastEthernet0/x-y_ to configure range and _(config-if-range) switchport access vlan x_ to define the vlan for all ports

Configure End User Devices

* Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
* Assign Student PC's IP's from VLAN 110
* Assign Lab PC's appropriate IP's

Connect Devices to Edge Switch
* Connect devices with Copper to appropriate ports

Verification that Step 1 is complete:
* Ping devices on same vlan and same switch
* Not able to ping different vlans or different switch

### 2. Configure Trunking

Configure trunk ports for Core switches
* Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches
* Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans
    * Use commands _(config-if) switchport mode trunk_ and _(config-if) switchport trunk allowed vlan x_

Configure trunk ports for Edge switches
* Configure FastEthernet 0/1 as trunk port for the appropriate vlans
    * Use commands _(config-if) switchport mode trunk_ and _(config-if) switchport trunk allowed vlan x_

### 3. Connect Edge Switches to Core

Create Cross-over cable connection between edge switch and core switch trunk ports

Verification: You should now be able to ping between two systems on the same VLAN on different switches

### 4. Enable Routing

The Core Switches are multi-layer and can route
We will use the EAST-Core Switch as the Router
* Enable routing on the the East-Core Switch
* Assign the router addresses from the table in step 1 to:
* VLANs 100, 110, 130, 140 to East-Core
    * Use commands _(config)ip routing_ to turn on routing on multilayer switches, _(config)interface vlan x_, and _(config-if)ip address [ROUTER ADDRESS] [SUBNET MASK]_

###5.  Configure East-West Trunk

* Configure Gigabit Ethernet 0/1 on both East and West core switches as trunk ports for defined vlans
* Copper "cross-over" connector to connect those trunk ports

Verification: You should be able to ping between all devices!

LAB Submission: Working Packet Tracer File