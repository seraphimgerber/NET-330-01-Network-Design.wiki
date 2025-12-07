## OSPF Authentication Assignment

1. Research OSPF authentication and submit the following:

A paragraph in your own words on potential security issues related to OSPF if authentication is not used:

Without OSPF authentication, a network is vulnerable to several serious security threats. An attacker could inject malicious routing advertisements into the network, causing routers to accept false routing information and redirect traffic to unauthorized destinations. This enables man-in-the-middle attacks where sensitive data can be intercepted or modified. Additionally, an attacker could introduce a rogue router that advertises itself as having the best path to all networks, creating a black hole where traffic is discarded or captured. Denial of service attacks are also possible by flooding the network with invalid OSPF packets, consuming router CPU resources and causing legitimate routing updates to be delayed or dropped. Without authentication, routers have no way to verify that OSPF messages are coming from legitimate, trusted devices, leaving the entire network topology vulnerable to manipulation.

A paragraph in your own words on how OSPF authentication works and the most common methods:

OSPF authentication ensures that routers only accept routing updates from trusted neighbors by requiring a shared secret or cryptographic key. There are three authentication methods: Null authentication (Type 0) provides no security and is the default; Simple password authentication (Type 1) sends a plaintext password in OSPF packets, which provides minimal security since the password can be intercepted; and MD5 cryptographic authentication (Type 2), which is the most secure and commonly recommended method. With MD5 authentication, routers use a shared secret key to generate a cryptographic hash of each OSPF packet. The receiving router computes its own hash using the same key and compares it to the received hash—if they match, the packet is accepted. This prevents tampering and replay attacks while keeping the actual key secret. MD5 authentication can be configured per interface or per OSPF area, with per-interface being more flexible for complex networks.

2. Configuring OSPF authentication:  Using the Packet Tracer Network from the OSPF PT Lab:

Document in writing and submit the configuration required to set-up OSPF Authentication on Routers 1 through 4. List the specific configuration lines for each router.

### Border-Router
```
interface GigabitEthernet0/2
 ip ospf message-digest-key 1 md5 password
 ip ospf authentication message-digest

router ospf 1
 area 0 authentication message-digest
```

### Datacenter-Router
```
interface GigabitEthernet0/0
 ip ospf message-digest-key 1 md5 password
 ip ospf authentication message-digest

interface GigabitEthernet0/1
 ip ospf message-digest-key 1 md5 password
 ip ospf authentication message-digest

interface GigabitEthernet0/2
 ip ospf message-digest-key 1 md5 password
 ip ospf authentication message-digest

router ospf 1
 area 0 authentication message-digest
```

### East-Router
```
interface GigabitEthernet0/0
 ip ospf message-digest-key 1 md5 password
 ip ospf authentication message-digest

router ospf 1
 area 0 authentication message-digest
```

### West-Router
```
interface GigabitEthernet0/0
 ip ospf message-digest-key 1 md5 password
 ip ospf authentication message-digest

router ospf 1
 area 0 authentication message-digest
```

Configure OSPF Authentication in the Packet Tracer file from the class lab. Submit the Packet Tracer file with OSPF Authentication in effect.

---
## Packet Tracer File

**[NET-330-Lab-OSPF-Authentication.pkt](https://github.com/seraphimgerber/NET-330-01-Network-Design/blob/main/Week%208/NET-330-Lab-OSPF-Authentication.pkt)**