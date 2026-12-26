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

### Connectivity Tests

From the PCs:

| From | Command | Path |
|---|---|---|
| PC0 | `ping 192.168.20.10` | HQ to Branch 1 |
| PC0 | `ping 192.168.30.10` | HQ to Branch 2 |
| PC2 | `ping 192.168.30.10` | Branch 1 to Branch 2, via HQ |

