
# Lab 13 - RIPv2 Dynamic Routing & ECMP

## 1. Overview

This lab demonstrates the implementation of dynamic IPv4 routing using Routing Information Protocol version 2 (RIPv2) in a redundant multi-router network.

The main objective is to understand how routers dynamically exchange routing information, select the best paths based on hop count, and install multiple equal-cost routes using Equal-Cost Multi-Path (ECMP).

The network was designed, configured, and tested using Cisco Packet Tracer as part of my CCNA 200-301 certification preparation.

## 2. Lab Objectives

- Configure IPv4 addressing on Cisco IOS devices.
- Implement RIPv2 dynamic routing.
- Understand Distance Vector routing protocols.
- Differentiate administrative distance from routing metrics.
- Configure passive interfaces.
- Disable automatic classful route summarization.
- Implement Equal-Cost Multi-Path (ECMP).
- Analyze directly connected, local, and dynamically learned routes.
- Troubleshoot IPv4 addressing and subnet mask configuration.
- Verify end-to-end connectivity using ICMP.

## 3. Technologies and Protocols

- Cisco IOS
- Cisco Packet Tracer
- IPv4
- RIPv2
- Distance Vector Routing
- ECMP
- CIDR
- Ethernet
- ICMP
- UDP

## 4. Network Topology

The network consists of four Cisco routers interconnected through a redundant Layer 3 topology, providing two possible paths between LAN 1 and LAN 4.

```text
                  10.0.12.0/30
              R1 ---------------- R2
              |                    |
LAN 1 --------|                    |
              |                    |
       10.0.13.0/30         10.0.24.0/30
              |                    |
              R3 ---------------- R4 -------- LAN 4
                  10.0.34.0/30
```

### Network Devices

| Device | Model | Quantity |
|--------|-------|----------|
| Router | Cisco 2911 | 4 |
| Switch | Cisco 2960 | 2 |
| End Device | PC | 2 |

## 5. IPv4 Addressing Plan

### Network Segments

| Network | Prefix | Purpose |
|---------|--------|---------|
| 192.168.1.0 | /24 | LAN 1 |
| 192.168.4.0 | /24 | LAN 4 |
| 10.0.12.0 | /30 | R1 - R2 |
| 10.0.13.0 | /30 | R1 - R3 |
| 10.0.24.0 | /30 | R2 - R4 |
| 10.0.34.0 | /30 | R3 - R4 |

### Router Interfaces

| Device | Interface | IPv4 Address | Prefix |
|--------|-----------|--------------|--------|
| R1 | G0/0 | 10.0.12.1 | /30 |
| R1 | G0/1 | 10.0.13.1 | /30 |
| R1 | G0/2 | 192.168.1.1 | /24 |
| R2 | G0/0 | 10.0.12.2 | /30 |
| R2 | G0/1 | 10.0.24.1 | /30 |
| R3 | G0/0 | 10.0.13.2 | /30 |
| R3 | G0/1 | 10.0.34.1 | /30 |
| R4 | G0/0 | 10.0.24.2 | /30 |
| R4 | G0/1 | 10.0.34.2 | /30 |
| R4 | G0/2 | 192.168.4.1 | /24 |

### End Device Configuration

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|--------|--------------|-------------|-----------------|
| PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC4 | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 |

## 6. RIPv2 Protocol Fundamentals

Routing Information Protocol (RIP) is an Interior Gateway Protocol (IGP) based on the Distance Vector routing algorithm.

Routers exchange routing information with neighboring routers, advertising destination networks and their associated metrics.

RIP uses hop count as its routing metric, meaning that routes are selected based on the number of router hops required to reach a destination.

### Protocol Characteristics

| Characteristic | Value |
|----------------|-------|
| Protocol | Routing Information Protocol |
| Version | RIPv2 |
| Protocol Category | IGP |
| Algorithm | Distance Vector |
| Metric | Hop Count |
| Default Administrative Distance | 120 |
| Maximum Valid Hop Count | 15 |
| Unreachable Metric | 16 |
| Default Update Interval | 30 seconds |
| Transport Protocol | UDP |
| UDP Port | 520 |
| Multicast Address | 224.0.0.9 |
| VLSM Support | Yes |
| CIDR Support | Yes |
| Equal-Cost Load Balancing | Supported |
| Unequal-Cost Load Balancing | Not Supported |

### RIP Message Types

RIP uses two primary message types:

- Request: Used to request routing information from neighboring routers.
- Response: Used to advertise routing information to neighboring routers.

RIPv2 periodically exchanges routing information using multicast address 224.0.0.9.

### RIPv1 vs RIPv2

| Feature | RIPv1 | RIPv2 |
|---------|-------|-------|
| Routing Type | Classful | Classless |
| Subnet Mask Advertisements | No | Yes |
| VLSM | No | Yes |
| CIDR | No | Yes |
| Update Delivery | Broadcast | Multicast |
| Destination Address | 255.255.255.255 | 224.0.0.9 |

## 7. Router Interface Configuration

### Router R1

```cisco
enable
configure terminal
hostname R1

interface GigabitEthernet0/0
 description LINK_TO_R2
 ip address 10.0.12.1 255.255.255.252
 no shutdown
exit

interface GigabitEthernet0/1
 description LINK_TO_R3
 ip address 10.0.13.1 255.255.255.252
 no shutdown
exit

interface GigabitEthernet0/2
 description LINK_TO_LAN_1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit

end
write memory
```

### Router R2

```cisco
enable
configure terminal
hostname R2

interface GigabitEthernet0/0
 description LINK_TO_R1
 ip address 10.0.12.2 255.255.255.252
 no shutdown
exit

interface GigabitEthernet0/1
 description LINK_TO_R4
 ip address 10.0.24.1 255.255.255.252
 no shutdown
exit

end
write memory
```

### Router R3

```cisco
enable
configure terminal
hostname R3

interface GigabitEthernet0/0
 description LINK_TO_R1
 ip address 10.0.13.2 255.255.255.252
 no shutdown
exit

interface GigabitEthernet0/1
 description LINK_TO_R4
 ip address 10.0.34.1 255.255.255.252
 no shutdown
exit

end
write memory
```

### Router R4

```cisco
enable
configure terminal
hostname R4

interface GigabitEthernet0/0
 description LINK_TO_R2
 ip address 10.0.24.2 255.255.255.252
 no shutdown
exit

interface GigabitEthernet0/1
 description LINK_TO_R3
 ip address 10.0.34.2 255.255.255.252
 no shutdown
exit

interface GigabitEthernet0/2
 description LINK_TO_LAN_4
 ip address 192.168.4.1 255.255.255.0
 no shutdown
exit

end
write memory
```

## 8. RIPv2 Configuration

### Router R1

```cisco
configure terminal

router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.1.0
 passive-interface GigabitEthernet0/2

end
write memory
```

### Router R2

```cisco
configure terminal

router rip
 version 2
 no auto-summary
 network 10.0.0.0

end
write memory
```

### Router R3

```cisco
configure terminal

router rip
 version 2
 no auto-summary
 network 10.0.0.0

end
write memory
```

### Router R4

```cisco
configure terminal

router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.4.0
 passive-interface GigabitEthernet0/2

end
write memory
```

## 9. Configuration Analysis

### Network Command

The RIP network command identifies interfaces whose IPv4 addresses belong to the specified classful network.

For example:

```cisco
network 10.0.0.0
```

On R1, this command enables RIP on:

- GigabitEthernet0/0: 10.0.12.1/30
- GigabitEthernet0/1: 10.0.13.1/30

With automatic summarization disabled, RIPv2 advertises the actual subnet prefixes:

```text
10.0.12.0/30
10.0.13.0/30
```

The network command does not create a static route or manually define a remote destination.

### No Auto-Summary

```cisco
no auto-summary
```

This command disables automatic classful route summarization, allowing RIPv2 to advertise specific subnet prefixes across classful network boundaries.

### Passive Interface

```cisco
passive-interface GigabitEthernet0/2
```

Passive interfaces were configured on R1 and R4 because their GigabitEthernet0/2 interfaces connect to end-user LANs rather than neighboring routers.

This configuration prevents outgoing RIP updates through these interfaces while allowing their network prefixes to be advertised through other RIP-enabled interfaces.

Benefits include:

- Reduced unnecessary routing traffic.
- Reduced exposure of routing information to end-user networks.
- Continued advertisement of LAN prefixes to neighboring routers.

## 10. Routing Table Verification

The routing tables were verified using:

```cisco
show ip route
```

### Routing Table Codes

| Code | Description |
|------|-------------|
| C | Directly Connected Route |
| L | Local Interface Address |
| R | RIP Learned Route |
| S | Static Route |

### Router R1

Relevant dynamically learned routes:

```text
R 10.0.24.0/30 [120/1] via 10.0.12.2
R 10.0.34.0/30 [120/1] via 10.0.13.2

R 192.168.4.0/24 [120/2] via 10.0.12.2
                  [120/2] via 10.0.13.2
```

R1 learned two equal-cost paths toward LAN 4.

### Router R2

```text
R 10.0.13.0/30 [120/1] via 10.0.12.1
R 10.0.34.0/30 [120/1] via 10.0.24.2
R 192.168.1.0/24 [120/1] via 10.0.12.1
R 192.168.4.0/24 [120/1] via 10.0.24.2
```

R2 successfully learned both LANs through its directly connected neighboring routers.

### Router R3

```text
R 10.0.12.0/30 [120/1] via 10.0.13.1
R 10.0.24.0/30 [120/1] via 10.0.34.2
R 192.168.1.0/24 [120/1] via 10.0.13.1
R 192.168.4.0/24 [120/1] via 10.0.34.2
```

R3 provides an alternative routing path between both LANs.

### Router R4

```text
R 10.0.12.0/30 [120/1] via 10.0.24.1
R 10.0.13.0/30 [120/1] via 10.0.34.1

R 192.168.1.0/24 [120/2] via 10.0.24.1
                  [120/2] via 10.0.34.1
```

R4 successfully learned two equal-cost paths toward LAN 1, confirming redundant routing information in both directions.

## 11. Administrative Distance and Metric

The following routing table entry illustrates how Cisco IOS displays administrative distance and routing metrics:

```text
R 192.168.4.0/24 [120/2] via 10.0.12.2
```

| Component | Meaning |
|-----------|---------|
| R | Route learned through RIP |
| 192.168.4.0/24 | Destination network |
| 120 | Administrative Distance |
| 2 | Hop Count Metric |
| 10.0.12.2 | Next-Hop IP Address |

Administrative distance determines the preferred routing information source when multiple sources provide routes to the same destination prefix.

The metric determines the preferred path among routes learned through the same routing protocol.

### Default Administrative Distance Comparison

| Route Source | AD |
|--------------|----|
| Directly Connected | 0 |
| Static Route | 1 |
| EIGRP Internal | 90 |
| OSPF | 110 |
| RIP | 120 |

A static route is preferred over a RIP route to the same prefix by default because it has a lower administrative distance, not necessarily because it provides a better physical path.

## 12. Equal-Cost Multi-Path (ECMP)

The implemented topology provides two paths between LAN 1 and LAN 4.

### Path A

```text
PC1 -> R1 -> R2 -> R4 -> PC4
```

### Path B

```text
PC1 -> R1 -> R3 -> R4 -> PC4
```

### Path Comparison

| Parameter | Path A | Path B |
|-----------|--------|--------|
| Next Hop from R1 | 10.0.12.2 | 10.0.13.2 |
| Administrative Distance | 120 | 120 |
| RIP Metric | 2 | 2 |
| Outgoing Interface | G0/0 | G0/1 |
| Installed in Routing Table | Yes | Yes |

Both routes have the same administrative distance and routing metric.

Therefore, RIP installs both routes into the routing table, enabling Equal-Cost Multi-Path.

Unlike EIGRP, RIP does not consider bandwidth or delay when calculating the best route.

Even if one path uses Fast Ethernet and another uses Gigabit Ethernet, RIP considers both paths equal when their hop counts are identical.

The routing tables confirmed the installation of multiple equal-cost paths.

## 13. Connectivity Testing

### Before Dynamic Routing

Before configuring RIPv2, connectivity between PC1 and PC4 was unsuccessful because R1 did not have a route toward the destination network.

```text
C:\> ping 192.168.4.10

Reply from 192.168.1.1: Destination host unreachable.
Reply from 192.168.1.1: Destination host unreachable.
Reply from 192.168.1.1: Destination host unreachable.
Request timed out.

Packets: Sent = 4, Received = 0, Lost = 4
```

### After Dynamic Routing

After implementing RIPv2, the routers successfully learned the remote network prefixes.

```text
C:\> ping 192.168.4.10

Request timed out.
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time=3ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125

Packets: Sent = 4, Received = 3, Lost = 1
```

### Test Results

| Test | Sent | Received | Packet Loss |
|------|------|----------|-------------|
| Before RIPv2 | 4 | 0 | 100% |
| After RIPv2 | 4 | 3 | 25% |

End-to-end connectivity was successfully established.

The initial timeout may have been related to ARP resolution or routing convergence. The exact cause was not independently verified.

## 14. Troubleshooting

### Issue 1 - Incorrect Subnet Mask on R2

During the initial interface configuration, R2's GigabitEthernet0/0 interface was temporarily configured with an incorrect /24 subnet mask.

Incorrect configuration:

```cisco
ip address 10.0.12.2 255.255.255.0
```

Corrected configuration:

```cisco
interface GigabitEthernet0/0
 ip address 10.0.12.2 255.255.255.252
```

The corrected /30 subnet mask ensured consistency with the point-to-point addressing plan.

### Issue 2 - Incorrect LAN Subnet Mask on R4

R4's LAN-facing interface was initially configured with a /30 subnet mask instead of /24.

Incorrect configuration:

```cisco
ip address 192.168.4.1 255.255.255.252
```

This configuration placed the gateway and PC4 in inconsistent IP subnets.

Corrected configuration:

```cisco
interface GigabitEthernet0/2
 ip address 192.168.4.1 255.255.255.0
```

The correction allowed R4 to identify and advertise the intended LAN prefix:

```text
192.168.4.0/24
```

### Issue 3 - Destination Host Unreachable

Before enabling dynamic routing, PC1 received ICMP Destination Unreachable messages from its default gateway.

The cause was the absence of routing information toward LAN 4.

After configuring RIPv2, the routers dynamically learned the remote networks and successfully established end-to-end connectivity.

## 15. Verification Commands

### Commands Used

```cisco
show ip interface brief
show ip route
write memory
```

### Additional Verification Commands

```cisco
show ip protocols
show ip route rip
show running-config
```

### Connectivity Testing

```bash
ping 192.168.4.10
```

## 16. Static vs Dynamic Routing

| Characteristic | Static Routing | Dynamic Routing |
|----------------|----------------|-----------------|
| Configuration | Manual | Protocol-based |
| Remote Network Discovery | Manual | Automatic |
| Adaptation to Topology Changes | Limited without additional mechanisms | Automatic after convergence |
| Scalability | Limited in large networks | Higher scalability |
| Routing Protocol Traffic | None | Present |
| Administrative Distance | 1 by default | Depends on the protocol |

This lab demonstrated how dynamic routing reduces manual configuration by allowing routers to exchange routing information and automatically learn remote network prefixes.

## 17. Lab Results

- Successfully configured four Cisco 2911 routers.
- Implemented RIPv2 across a redundant Layer 3 topology.
- Established dynamic route exchange between routers.
- Configured passive interfaces on end-user LANs.
- Verified directly connected and local routes.
- Verified dynamically learned RIP routes.
- Confirmed ECMP route installation in R1 and R4.
- Identified and corrected subnet mask configuration errors.
- Established end-to-end ICMP connectivity.

Link failure recovery and convergence were studied conceptually but were not experimentally validated in this lab.

## 18. Key Takeaways

Through this lab, I developed a practical understanding of how Distance Vector routing protocols operate and how routers exchange information about remote networks.

I learned how administrative distance and routing metrics influence route selection, and how RIPv2 enables ECMP when multiple paths have identical hop counts.

This exercise also demonstrated the importance of accurate IPv4 addressing, subnet mask consistency, passive interface configuration, and routing table verification.

## 19. Conclusion

The RIPv2 implementation successfully established dynamic routing between two geographically separated logical LAN segments within a simulated redundant network.

The routing tables confirmed that routers automatically learned remote networks and installed multiple equal-cost routes without requiring individual static route configuration.

Although RIP has limitations related to hop count, scalability, and path selection, it provides a valuable foundation for understanding more advanced routing protocols such as EIGRP and OSPF.

This lab strengthens my practical networking, Cisco IOS configuration, Layer 3 troubleshooting, and dynamic routing skills as part of my CCNA 200-301 certification journey.

## 20. Lab Environment

- Simulator: Cisco Packet Tracer
- Devices: Cisco 2911 and Cisco 2960
- Certification Track: Cisco CCNA 200-301
- Category: Dynamic Routing
- Difficulty: Intermediate
- Lab Status: Completed

## Author

**Saul V. | Developer**

Systems Engineering Student | Networking & Cybersecurity Enthusiast

CCNA 200-301 Networking Labs Portfolio
