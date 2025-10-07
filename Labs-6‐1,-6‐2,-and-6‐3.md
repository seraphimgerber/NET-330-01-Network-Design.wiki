# Lab 6-1: Static NAT Configuration

## Setting NAT Interfaces
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```

## Creating Static NAT Mapping
```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```

**Explanation:** Maps internal IP 10.0.0.2 to public IP 50.0.0.1. One-to-one permanent translation.

---

# Lab 6-2: PAT Configuration

```
## Setting NAT Interfaces
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```

## Creating NAT Pool
```
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

## Creating Access List
```
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```

## Applying PAT with Overload
```
R1(config)#ip nat inside source list 1 pool test overload
```

**Explanation:** Allows multiple internal IPs (192.168.0.0/24) to share one public IP (30.0.0.120) using port numbers.

---

# Lab 6-3: Combined NAT Configuration

## PAT Configuration (Foster & Skiff Networks)

### Setting NAT Interfaces
```
CC-Border(config)#interface FastEthernet 0/1
CC-Border(config-if)#ip nat inside
CC-Border(config-if)#exit
CC-Border(config)#interface GigabitEthernet 1/1
CC-Border(config-if)#ip nat outside
CC-Border(config-if)#exit
```
### Creating NAT Pool
```
CC-Border(config)#ip nat pool CCPAT 219.93.144.10 219.93.144.10 netmask 255.255.255.0
```

### Creating Access List (Multiple Networks)
```
CC-Border(config)#access-list 1 permit 192.168.3.0 0.0.0.255
CC-Border(config)#access-list 1 permit 192.168.1.0 0.0.0.255
```

### Applying PAT
```
CC-Border(config)#ip nat inside source list 1 pool CCPAT overload
```

## Static NAT Configuration (Pub Web Server)
```
CC-Border(config)#ip nat inside source static 192.168.7.3 219.93.144.50
```

## Required Routing

### On CC Border Router
```
CC-Border(config)#ip route 0.0.0.0 0.0.0.0 219.93.144.2
```

### On Burlington Telecom Router
```
BTRouter(config)#ip route 219.93.144.0 255.255.255.0 219.93.144.1
```