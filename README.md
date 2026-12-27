# Hub-and-Spoke Static Routing Lab

Three sites connected over point-to-point WAN links using IPv4 static routes. HQ (R1) is the hub, Branch 1 (R2) and Branch 2 (R3) are the spokes. Traffic between the two branches goes through HQ.

![Topology](images/topology.png)

## Equipment

- 3 x Cisco 2911 routers
- 3 x Cisco 2960 switches
- 6 x PCs

## IP Addressing

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | - |
| R1 | G0/1 | 10.0.0.1 | 255.255.255.252 | - |
| R1 | G0/2 | 10.0.0.5 | 255.255.255.252 | - |
| R2 | G0/0 | 192.168.20.1 | 255.255.255.0 | - |
| R2 | G0/1 | 10.0.0.2 | 255.255.255.252 | - |
| R3 | G0/0 | 192.168.30.1 | 255.255.255.0 | - |
| R3 | G0/1 | 10.0.0.6 | 255.255.255.252 | - |
| PC0 | Fa0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | Fa0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | Fa0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | Fa0 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC4 | Fa0 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC5 | Fa0 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |

## Router Configuration

### R1 (HQ)

```
enable
configure terminal
hostname R1
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
interface g0/2
 ip address 10.0.0.5 255.255.255.252
 no shutdown
exit
ip route 192.168.20.0 255.255.255.0 10.0.0.2
ip route 192.168.30.0 255.255.255.0 10.0.0.6
end
copy running-config startup-config
```

### R2 (Branch 1)

```
enable
configure terminal
hostname R2
interface g0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.30.0 255.255.255.0 10.0.0.1
end
copy running-config startup-config
```

### R3 (Branch 2)

```
enable
configure terminal
hostname R3
interface g0/0
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 10.0.0.6 255.255.255.252
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.0.0.5
ip route 192.168.20.0 255.255.255.0 10.0.0.5
end
copy running-config startup-config
```

## Verification

### R1

`show ip interface brief`

![R1 interfaces](images/r1_int.png)

`show ip route`

![R1 routing table](images/r1_route.png)

### R2

`show ip interface brief`

![R2 interfaces](images/r2_int.png)

`show ip route`

![R2 routing table](images/r2_route.png)

### R3

`show ip interface brief`

![R3 interfaces](images/r3_int.png)

`show ip route`

![R3 routing table](images/r3_route.png)



## Migration to Single-Area OSPF

The static routes were replaced with OSPF (process 1, area 0) on the same topology.

### Remove Static Routes

```
! R1
no ip route 192.168.20.0 255.255.255.0 10.0.0.2
no ip route 192.168.30.0 255.255.255.0 10.0.0.6

! R2
no ip route 192.168.10.0 255.255.255.0 10.0.0.1
no ip route 192.168.30.0 255.255.255.0 10.0.0.1

! R3
no ip route 192.168.10.0 255.255.255.0 10.0.0.5
no ip route 192.168.20.0 255.255.255.0 10.0.0.5
```

![R1 after removing static routes](images/r1_no_route.png)

### OSPF Configuration

#### R1

```
interface loopback 0
 ip address 1.1.1.1 255.255.255.255
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 passive-interface g0/0
```

![R1 OSPF configuration](images/r1_ospf.png)

#### R2

```
interface loopback 0
 ip address 2.2.2.2 255.255.255.255
router ospf 1
 router-id 2.2.2.2
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 passive-interface g0/0
```

![R2 OSPF configuration](images/r2_ospf.png)

#### R3

```
interface loopback 0
 ip address 3.3.3.3 255.255.255.255
router ospf 1
 router-id 3.3.3.3
 network 192.168.30.0 0.0.0.255 area 0
 network 10.0.0.4 0.0.0.3 area 0
 passive-interface g0/0
```

![R3 OSPF configuration](images/r3_ospf.png)

### OSPF Verification

```
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
```

![R1 OSPF verification](images/r1_verify.png)

![R2 OSPF verification](images/r2_verify.png)

![R3 OSPF verification](images/r3_verify.png)

### Results

- R1 has a FULL adjacency with both R2 and R3.
- Each router learned the remote LANs through OSPF.
- Branch-to-branch routes go through HQ with a metric of 3.
- R2 and R3 now learn each other's WAN subnet, which the static setup lacked.


### End-to-End Connectivity Tests

Pings from PC0 (192.168.10.10):

| Destination | Device | Received | TTL |
|---|---|---|---|
| 192.168.10.11 | PC1 | 4/4 | 128 |
| 192.168.20.10 | PC2 | 3/4 | 126 |
| 192.168.20.11 | PC3 | 3/4 | 126 |
| 192.168.30.10 | PC4 | 3/4 | 126 |
| 192.168.30.11 | PC5 | 3/4 | 126 |

All five hosts are reachable. The single timeout on each remote ping is the first packet, most likely due to ARP resolution. TTL 126 shows the traffic crossed two routers, while PC1 (TTL 128) is on the same LAN.

![PC0 ping tests, part 1](images/pc_test1.png)

![PC0 ping tests, part 2](images/pc_test2.png)