Class lab to Design Network for a School and Build in Packet Tracer.

## 1. Design Addressing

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