# NET-330: Week 12

## Review: Routing, NAT, BGP and IPv6

These are the main ideas I took from this week's quiz material and the IPv6 presentation.

### Routers and Routing Protocols

An IP router does two main jobs. Routing is building and maintaining the routing table, which tells the router where each network is. Forwarding is looking at an incoming packet's destination address and sending it out the correct interface.

A routing protocol exists so routers can share what they know and fill in their routing tables automatically, instead of me typing in every route by hand. When something changes, the protocol updates the tables.

When a packet matches more than one route, the router uses the longest prefix match, which means the most specific route wins. For example, 192.168.3.117 matches both 192.168.0.0/16 and 192.168.3.0/24, so the /24 route is used. A 192.168.3.128/25 route would not match, since that range starts at .128.

Distance vector and link state protocols work differently:

| Type | How it works | Example |
|---|---|---|
| Distance vector | Routers share their routing tables with neighbors and only know the distance and direction to a network | RIP |
| Link state | Every router builds a full map of the network and calculates its own shortest paths | OSPF |

### OSPF Areas

An area is a group of routers that share the same link-state database. Areas limit how far updates travel, so one change does not make every router recalculate. Area 0 is the backbone, and all other areas connect to it.

### Autonomous Systems, IGP and EGP

An autonomous system (AS) is a group of networks run by one organization under a single routing policy, identified by an AS number. An IGP routes inside one AS (OSPF, RIP). An EGP routes between ASes, and BGP is the one used today.

### BGP Peers

A BGP peer (neighbor) is another BGP router that this router has a TCP session with on port 179. If the peer is in a different AS it is an eBGP peer, and if it is in the same AS it is an iBGP peer. Peers are not discovered automatically, so each side is configured by hand. The three general steps are:

1. Start the process with `router bgp <AS number>`
2. Define the neighbors with `neighbor <peer IP> remote-as <peer AS>`
3. Advertise networks with `network <address> mask <subnet mask>`

### NAT

Two reasons to use NAT are that it saves public IP addresses, since many private hosts can share one or a few public ones, and it hides the internal addressing from the outside. There are three common types:

| Type | What it does |
|---|---|
| Static NAT | Fixed one-to-one mapping, used for servers that need to be reached from outside |
| Dynamic NAT | Private addresses are mapped to a pool of public addresses as needed |
| PAT (overload) | Many private addresses share one public address, with port numbers keeping connections apart |

### Reading an ACL

ACLs are checked from top to bottom and the first match wins. Anything that matches no rule is dropped by the hidden deny all at the end. Because of that, an ACL that only permits one host to one server blocks every other host, and it also blocks that same host from reaching any other server. In the quiz example, the permit rule only covered one server (192.168.4.100), so a second web server on the same network would not have been reachable by anyone.

### IPv6 Basics

- IPv6 addresses are 128 bits long, written as eight groups of hex separated by colons
- Leading zeros in a group can be dropped, and one run of all-zero groups can be replaced with `::` (only once per address)
- A typical global prefix is a /48 from the ISP, which leaves 16 bits for subnets, and each subnet is a /64
- Link-local addresses start with FE80 and only work on the local link, so they cannot be reached across a router
- Hosts can build their own address with SLAAC. They learn the prefix from the router and add an interface ID built from the MAC address (EUI-64)
- Neighbor Discovery Protocol (NDP) uses ICMPv6 and replaces ARP. It also carries the router advertisements that SLAAC depends on
- DHCPv6 uses four messages, Solicit, Advertise, Request and Reply (SARR), instead of DORA

---

## Lab: IPv6 Between Two Sites

In this lab I connected a Champlain College network and a Middlebury College network over an ISP (VTEL) using IPv6. The goal was for the Champlain Host to ping the Middlebury Host.

### Addressing

| Network | Prefix |
|---|---|
| Champlain College | 2620:E4:C000::/64 |
| Middlebury College | 2001:1890:139D::/64 |
| VTEL ISP link | 1800:2200:185::/64 |

On each college router, Fa0/1 faces the local LAN and Fa0/0 faces the VTEL switch. The LAN hosts get their addresses with SLAAC, and the college routers get their ISP-side addresses with `ipv6 address autoconfig`. VTEL uses EUI-64 on its interface.

### Configuration

I configured VTEL first so the college routers had something to autoconfigure from.

**VTEL Router**
```
enable
config terminal
ipv6 unicast-routing
interface fastEthernet 0/0
 ipv6 address 1800:2200:185::/64 eui-64
 no shutdown
 ipv6 rip 1 enable
 exit
end
copy run start
```

**CC-R (Champlain)**
```
enable
config terminal
ipv6 unicast-routing
interface fastEthernet 0/1
 ipv6 address 2620:E4:C000::1/64
 no shutdown
 ipv6 rip 1 enable
 exit
interface fastEthernet 0/0
 ipv6 address autoconfig
 no shutdown
 ipv6 rip 1 enable
 exit
end
copy run start
```

**MC-R (Middlebury)**
```
enable
config terminal
ipv6 unicast-routing
interface fastEthernet 0/1
 ipv6 address 2001:1890:139D::1/64
 no shutdown
 ipv6 rip 1 enable
 exit
interface fastEthernet 0/0
 ipv6 address autoconfig
 no shutdown
 ipv6 rip 1 enable
 exit
end
copy run start
```

On each host I opened Desktop, IP Configuration and clicked Auto Config under IPv6. The Champlain Host picked up an address starting with 2620:e4:c000 and the Middlebury Host picked up one starting with 2001:1890:139d.

### What the Commands Do

- `ipv6 unicast-routing` turns on IPv6 routing. Cisco routers do not route IPv6 between interfaces until this is entered, and it also makes the router send router advertisements for SLAAC.
- `ipv6 address <prefix>/64 eui-64` sets the prefix and builds the host part from the interface's MAC address.
- `ipv6 address autoconfig` lets the router build its own address from the router advertisements on the link.
- `ipv6 rip 1 enable` turns on IPv6 RIP for that interface and advertises its network. It has to be on every interface that should be advertised.

### Troubleshooting

**Missing connected route.** The lab says to use `ipv6 general-prefix` and then give the LAN interface an address from that prefix. When I did that, `show ipv6 interface brief` showed the address and both interfaces were up/up, but `show ipv6 route` had no `C` or `L` entry for the LAN network. Because the router did not have the connected route, it never advertised the network with RIP, and the other site had no way to reply. I removed the general-prefix address and entered the address directly (`ipv6 address 2620:E4:C000::1/64`). The `C` and `L` routes showed up right away. I did the same on MC-R.

**Commands failing in user mode.** `config terminal` and `interface` gave "Invalid input" errors and `no shutdown` made the router try to look up a hostname. The prompt was `CC-R>`, which is user mode. Typing `enable` to get to `CC-R#` fixed it. I also mistyped `termial` once, which is why I now look at the prompt first.

**Pinging the wrong address.** The host screen shows a global address and an FE80 link-local address. To ping across routers I use the global address, because link-local addresses only work on the same link.

### Verification

- `show ipv6 interface brief` on CC-R showed Fa0/0 with an FE80 address and a 1800:2200:185 address, and Fa0/1 with 2620:E4:C000::1, both up/up.
- `show ipv6 protocols` showed `rip 1` on FastEthernet0/0 and FastEthernet0/1.
- `show ipv6 route` on CC-R listed `C` and `L` routes for its LAN and an `R` route for 2001:1890:139D::/64 learned from RIP.
- `show ipv6 route` on MC-R listed `C` and `L` routes for its LAN and an `R` route for 2620:E4:C000::/64 learned from RIP.
- The final test is a ping from the Champlain Host to the Middlebury Host's global address.

### Tech Journal: How to Configure IPv6 Between Sites

1. Turn on IPv6 routing on every router with `ipv6 unicast-routing`.
2. Give the ISP router an address on the shared link, using `eui-64` to build the host part.
3. Let the customer routers get their ISP-side address with `ipv6 address autoconfig`, and give each LAN interface a static address ending in `::1/64`.
4. Make sure every interface is up with `no shutdown`.
5. Enable `ipv6 rip 1 enable` on every IPv6 interface on all three routers so the networks are advertised.
6. Set the hosts to Auto Config so they use SLAAC.
7. Check `show ipv6 route` on each router. Each one should have a `C` route for its own networks and `R` routes for the others, then ping between the hosts using their global addresses.

### Key Ideas

- IPv6 does not route between interfaces by default, and `ipv6 unicast-routing` has to be turned on first.
- SLAAC lets hosts and routers build their own addresses from the router's prefix, so no DHCP server is needed.
- RIP only advertises networks on interfaces where `ipv6 rip 1 enable` is set, and a network without a connected route is not advertised at all.
- A global address is used to reach other networks, and a link-local address stays on the local link.
