# NET-330: Final Project Part 1

## Overview

This is the hospital network. Part 1 has the subnet table for all sites and the full design in Packet Tracer. The Main Campus (Main Border, Core, East, Central and West) is fully configured with OSPF. North and South are built and cabled to the ISP with their VLANs, addresses and default routes, but they do not run OSPF, as the assignment only asks for it on the Main Campus. The Packet Tracer file is `FinalProject_Part1.pkt`.

I used 172.16.0.0/16 for the hospital and 152.16.10.0/30 for the link between the Main Border router and the ISP. The VLANs with the most hosts (Clinic and Guest at /22, BuildingControl at /23) were given space first, then the /24s, so nothing overlaps.

## Subnet and VLAN Table

| Site | VLAN | Name | Network | Mask | Gateway |
|---|---|---|---|---|---|
| Main | 20 | Clinic | 172.16.0.0/22 | 255.255.252.0 | 172.16.0.1 |
| Main | 30 | Guest | 172.16.4.0/22 | 255.255.252.0 | 172.16.4.1 |
| Main | 40 | BuildingControl | 172.16.8.0/23 | 255.255.254.0 | 172.16.8.1 |
| Main | 10 | Backbone | 172.16.10.0/24 | 255.255.255.0 | Central .1, East .2, West .3, Border .4 |
| Main | 50 | Psych | 172.16.11.0/24 | 255.255.255.0 | 172.16.11.1 |
| Main | 60 | Counseling | 172.16.12.0/24 | 255.255.255.0 | 172.16.12.1 |
| Main | 70 | Production | 172.16.13.0/24 | 255.255.255.0 | 172.16.13.1 |
| Main | 80 | Development | 172.16.14.0/24 | 255.255.255.0 | 172.16.14.1 |
| Main | 90 | HealthRecords | 172.16.15.0/24 | 255.255.255.0 | 172.16.15.1 |
| South | 110 | Clinic | 172.16.16.0/24 | 255.255.255.0 | 172.16.16.1 |
| South | 120 | Guest | 172.16.17.0/24 | 255.255.255.0 | 172.16.17.1 |
| South | 130 | BuildingControl | 172.16.18.0/24 | 255.255.255.0 | 172.16.18.1 |
| North | 210 | Clinic | 172.16.19.0/24 | 255.255.255.0 | 172.16.19.1 |
| North | 220 | Guest | 172.16.20.0/24 | 255.255.255.0 | 172.16.20.1 |
| North | 230 | BuildingControl | 172.16.21.0/24 | 255.255.255.0 | 172.16.21.1 |
| Border to ISP | none | Link | 152.16.10.0/30 | 255.255.255.252 | Border .1, ISP .2 |

## Main Campus Design

- **Main-Border** (2911) connects to the Core switch on Gi0/0 and to the ISP on Gi0/1.
- **Core-SW** (2960) connects the three distribution switches with trunks.
- **West-Dist, Central-Dist, East-Dist** are 3560 multilayer switches. They route between VLANs with SVIs and run OSPF.
- **West-Edge, Central-Edge, DC-Edge, East-Edge** are 2960 access switches with the workstations.

| Device | Connects to |
|---|---|
| Main-Border Gi0/0 | Core-SW Fa0/1 |
| Main-Border Gi0/1 | ISP Gi0/0 |
| Core-SW Fa0/2, Fa0/3, Fa0/4 | West-Dist, Central-Dist, East-Dist (Fa0/1 on each) |
| West-Dist Fa0/2 | West-Edge Fa0/1 |
| Central-Dist Fa0/2, Fa0/3 | Central-Edge Fa0/1, DC-Edge Fa0/1 |
| East-Dist Fa0/2 | East-Edge Fa0/1 |

| Workstation | Location | VLAN | IP address | Gateway |
|---|---|---|---|---|
| PC0 | West | 60 Counseling | 172.16.12.10/24 | 172.16.12.1 |
| PC1 | West | 20 Clinic | 172.16.0.10/22 | 172.16.0.1 |
| PC2 | Central | 20 Clinic | 172.16.0.11/22 | 172.16.0.1 |
| PC3 | Data Center | 70 Production | 172.16.13.10/24 | 172.16.13.1 |
| PC4 | East | 50 Psych | 172.16.11.10/24 | 172.16.11.1 |

## North and South (built, not part of the OSPF test)

| Device | Connection | Address |
|---|---|---|
| North-Dist (3560) Fa0/1, routed port | ISP Gi0/1 | 89.25.202.1/30 (ISP side .2) |
| South-Dist (3560) Fa0/1, routed port | ISP Gi0/2 | 212.232.16.1/30 (ISP side .2) |
| North-Dist Fa0/2 (trunk) | North-Edge Fa0/1 | VLANs 210, 220, 230 |
| South-Dist Fa0/2 (trunk) | South-Edge Fa0/1 | VLANs 110, 120, 130 |

Each distribution switch has `ip routing`, an SVI for each VLAN (gateway .1 of each /24 in the table) and a default route to the ISP. The edge switches have the VLANs defined, a trunk on Fa0/1 and one access port per VLAN (Fa0/2 Clinic, Fa0/3 Guest, Fa0/4 BuildingControl). The public /30 links come out of the assigned networks 89.25.202.0/24 and 212.232.16.0/24.

## Configuration

**Layer 3 switch (Central-Dist example)**
```
enable
config terminal
hostname Central-Dist
ip routing
interface range fastEthernet 0/1 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit
interface vlan 10
 ip address 172.16.10.1 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 HospitalKey1
 exit
interface vlan 20
 ip address 172.16.0.1 255.255.252.0
 exit
router ospf 1
 passive-interface default
 no passive-interface vlan 10
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.0.0 0.0.3.255 area 0
 exit
end
copy run start
```
The other SVIs on Central-Dist follow the same pattern. West-Dist and East-Dist are the same with their own VLANs, and the Backbone SVI is .3 on West and .2 on East.

**Main-Border**
```
enable
config terminal
hostname Main-Border
interface gigabitEthernet 0/0
 ip address 172.16.10.4 255.255.255.0
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 HospitalKey1
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 152.16.10.1 255.255.255.252
 no shutdown
 exit
ip route 0.0.0.0 0.0.0.0 152.16.10.2
router ospf 1
 passive-interface default
 no passive-interface gigabitEthernet 0/0
 network 172.16.10.0 0.0.0.255 area 0
 default-information originate
 end
copy run start
```

**Access switch (West-Edge example)**
```
enable
config terminal
hostname West-Edge
vlan 20
 name Clinic
vlan 60
 name Counseling
interface fastEthernet 0/1
 switchport mode trunk
 exit
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 60
 exit
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 20
 end
copy run start
```

## What Works

**OSPF with authentication.** All four Backbone routers (Central, East, West and Border) form adjacencies on VLAN 10 using MD5 authentication. Output from Main-Border:

```
Main-Border#show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
172.16.12.1       1   FULL/BDR        00:00:35    172.16.10.3     GigabitEthernet0/0
172.16.15.1       1   FULL/DROTHER    00:00:32    172.16.10.1     GigabitEthernet0/0
172.16.11.1       1   FULL/DROTHER    00:00:38    172.16.10.2     GigabitEthernet0/0
```

**Routing table.** Main-Border learns every Main Campus VLAN through OSPF and has a static default route to the ISP:

```
Main-Border#show ip route
Gateway of last resort is 152.16.10.2 to network 0.0.0.0

     152.16.0.0/16 is variably subnetted, 2 subnets, 2 masks
C       152.16.10.0/30 is directly connected, GigabitEthernet0/1
L       152.16.10.1/32 is directly connected, GigabitEthernet0/1
     172.16.0.0/16 is variably subnetted, 10 subnets, 4 masks
O       172.16.0.0/22 [110/2] via 172.16.10.1, GigabitEthernet0/0
O       172.16.4.0/22 [110/2] via 172.16.10.1, GigabitEthernet0/0
O       172.16.8.0/23 [110/2] via 172.16.10.1, GigabitEthernet0/0
C       172.16.10.0/24 is directly connected, GigabitEthernet0/0
L       172.16.10.4/32 is directly connected, GigabitEthernet0/0
O       172.16.11.0/24 [110/2] via 172.16.10.2, GigabitEthernet0/0
O       172.16.12.0/24 [110/2] via 172.16.10.3, GigabitEthernet0/0
O       172.16.13.0/24 [110/2] via 172.16.10.1, GigabitEthernet0/0
O       172.16.14.0/24 [110/2] via 172.16.10.1, GigabitEthernet0/0
O       172.16.15.0/24 [110/2] via 172.16.10.1, GigabitEthernet0/0
S*   0.0.0.0/0 [1/0] via 152.16.10.2
```

**Pings between VLANs.** From PC4 (Psych, East) to every other workstation:

| Destination | Location and VLAN | Result |
|---|---|---|
| 172.16.12.10 | West, Counseling | Replies, TTL 126 |
| 172.16.0.10 | West, Clinic | Replies, TTL 126 |
| 172.16.0.11 | Central, Clinic | Replies, TTL 126 |
| 172.16.13.10 | Data Center, Production | Replies, TTL 126 |

The first request in each test timed out (or the first two for 172.16.0.10) while ARP resolved, and the rest replied. The TTL of 126 shows the traffic crossed two routed hops, from East-Dist to Central-Dist or West-Dist.

## What Does Not Work or Is Not Done

- North and South do not run OSPF (the assignment only asks for it on the Main Campus) and have no workstations, so they are not part of the ping tests. Each has a 3560 border/distribution switch and a 2960 edge switch, plus a default route to the ISP.
- The ISP router has no route back to the hospital, so a ping from the hospital out to the ISP side only goes one way. I did not add a return route because the ISP is outside the hospital network.
- Guest, BuildingControl, Development and HealthRecords have SVIs and OSPF routes but no workstation in them yet, so I confirmed those routes in the routing table only and not with a ping.
- The Guest VLAN has no ACL, so Guest hosts could reach internal VLANs. I did not restrict it because the assignment does not ask for it.

## Troubleshooting Notes

- 3560 switches need `switchport trunk encapsulation dot1q` before `switchport mode trunk`. The 2960 switches do not, and entering it there gives an error.
- A multilayer switch does not route until `ip routing` is entered.
- OSPF neighbors only come up when the area, network type and the MD5 key number and password match on both sides.
- `passive-interface default` stops OSPF on the user VLANs, so only the Backbone VLAN forms neighbors. The user networks are still advertised through their `network` statements.
