# Lab 15 - OSPFv2 Single-Area Dynamic Routing and ECMP

## 1. Overview

This laboratory demonstrates the implementation, configuration, and verification of Open Shortest Path First version 2 (OSPFv2) in a redundant enterprise network using Cisco Packet Tracer.

The network consists of four interconnected routers operating within OSPF Area 0, providing dynamic routing between four independent LANs.

The main purpose of this laboratory is to understand Link-State routing protocols, OSPF neighbor relationships, Link-State Database (LSDB), interface costs, and Equal-Cost Multi-Path (ECMP) routing.

## 2. Laboratory Information

| Parameter | Description |
|---|---|
| Certification | Cisco CCNA 200-301 |
| Laboratory | 15 |
| Topic | OSPFv2 Single-Area Routing |
| Routing Protocol | OSPFv2 |
| Routing Algorithm | SPF (Dijkstra) |
| OSPF Area | Area 0 - Backbone |
| Administrative Distance | 110 |
| Routing Metric | Cost |
| Simulator | Cisco Packet Tracer |
| Date | December 5, 2026 |
| Author | Carlos Saul Villabona Pinilla |

## 3. Learning Objectives

- Implement OSPFv2 in a single-area network.
- Configure IPv4 addressing on routers and end devices.
- Configure unique OSPF Router IDs.
- Understand the local significance of OSPF Process IDs.
- Calculate and apply wildcard masks.
- Configure passive interfaces on LAN-facing interfaces.
- Establish OSPF neighbor relationships.
- Verify dynamically learned routes.
- Inspect the OSPF Link-State Database.
- Identify Type 1 and Type 2 LSAs.
- Analyze OSPF interface costs.
- Verify Equal-Cost Multi-Path routing.
- Test connectivity between remote LANs.

## 4. Network Topology

The network implements a redundant topology consisting of four routers, four switches, and four end devices.

All participating OSPF interfaces belong to Area 0.

```text
     LAN 1                        LAN 2
192.168.10.0/24              192.168.20.0/24
       |                            |
      SW1                          SW2
       |                            |
      R1 ------ 10.0.12.0/30 ------ R2
       |                            |
       |                            |
 10.0.13.0/30                 10.0.24.0/30
       |                            |
       |                            |
      R3 ------ 10.0.34.0/30 ------ R4
       |                            |
      SW3                          SW4
       |                            |
192.168.30.0/24              192.168.40.0/24
     LAN 3                        LAN 4

             OSPF AREA 0
```

The redundant design provides multiple potential paths between routers and enables ECMP when the accumulated OSPF costs are equal.

## 5. IPv4 Addressing Table

### Router Interfaces

| Device | Interface | IPv4 Address | Prefix |
|---|---|---|---|
| R1 | G0/0 | 10.0.12.1 | /30 |
| R1 | G0/1 | 10.0.13.1 | /30 |
| R1 | G0/2 | 192.168.10.1 | /24 |
| R2 | G0/0 | 10.0.12.2 | /30 |
| R2 | G0/1 | 10.0.24.1 | /30 |
| R2 | G0/2 | 192.168.20.1 | /24 |
| R3 | G0/0 | 10.0.13.2 | /30 |
| R3 | G0/1 | 10.0.34.1 | /30 |
| R3 | G0/2 | 192.168.30.1 | /24 |
| R4 | G0/0 | 10.0.24.2 | /30 |
| R4 | G0/1 | 10.0.34.2 | /30 |
| R4 | G0/2 | 192.168.40.1 | /24 |

### End Devices

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC4 | 192.168.40.10 | 255.255.255.0 | 192.168.40.1 |

## 6. OSPF Configuration Parameters

| Router | Process ID | Router ID | Area | Passive Interface |
|---|---|---|---|---|
| R1 | 1 | 1.1.1.1 | 0 | G0/2 |
| R2 | 2 | 2.2.2.2 | 0 | G0/2 |
| R3 | 1 | 3.3.3.3 | 0 | G0/2 |
| R4 | 1 | 4.4.4.4 | 0 | G0/2 |

Different OSPF Process IDs were used to demonstrate that the Process ID is locally significant.

R1 and R2 successfully established an OSPF adjacency despite using different Process IDs.

## 7. OSPF Configuration

### R1

```cisco
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/2
```

### R2

```cisco
router ospf 2
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.24.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/2
```

### R3

```cisco
router ospf 1
 router-id 3.3.3.3
 network 10.0.13.0 0.0.0.3 area 0
 network 10.0.34.0 0.0.0.3 area 0
 network 192.168.30.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/2
```

### R4

```cisco
router ospf 1
 router-id 4.4.4.4
 network 10.0.24.0 0.0.0.3 area 0
 network 10.0.34.0 0.0.0.3 area 0
 network 192.168.40.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/2
```

These configuration examples reproduce the observed OSPF parameters. The original screenshots confirm the effective Router IDs but do not establish the selection method for every router.

## 8. Passive Interface Implementation

The GigabitEthernet0/2 interface on each router was configured as a passive interface because it connects to an end-user LAN.

This configuration prevents unnecessary OSPF Hello packets from being transmitted toward end devices while allowing the corresponding LAN prefixes to remain advertised through OSPF.

Benefits include:

- Reduced unnecessary routing protocol traffic.
- Prevention of OSPF neighbor formation on user-facing interfaces.
- Improved control over routing protocol participation.
- Continued advertisement of internal LAN networks.

## 9. OSPF Neighbor Verification

The following command was used to inspect OSPF neighbor relationships:

```cisco
show ip ospf neighbor
```

The expected neighbors in the complete topology are:

| Router | Expected Neighbors |
|---|---|
| R1 | R2 and R3 |
| R2 | R1 and R4 |
| R3 | R1 and R4 |
| R4 | R2 and R3 |

The captured output confirmed FULL adjacencies during the implementation process.

For example, R4 displayed the following neighbors:

| Neighbor ID | State | Neighbor Address |
|---|---|---|
| 3.3.3.3 | FULL/DR | 10.0.34.1 |
| 2.2.2.2 | FULL/DR | 10.0.24.1 |

The FULL state indicates successful database synchronization between adjacent OSPF routers.

## 10. OSPF Metric Analysis

OSPF uses Cost as its routing metric.

By default, Cisco IOS calculates the interface cost using the following formula:

```text
OSPF Cost = Reference Bandwidth / Interface Bandwidth
```

The default reference bandwidth is 100 Mbps.

For a GigabitEthernet interface:

```text
100 Mbps / 1000 Mbps = 0.1

Minimum OSPF Cost = 1
```

The minimum OSPF interface cost is 1.

All participating GigabitEthernet interfaces displayed an OSPF cost of 1 during verification.

Unlike RIP, OSPF selects paths based on accumulated cost rather than hop count.

## 11. Equal-Cost Multi-Path (ECMP)

One of the main achievements of this laboratory was the verification of ECMP.

R1 learned two equal-cost paths toward the network 192.168.40.0/24.

### Path 1

```text
R1 -> R2 -> R4 -> LAN 4

Total Cost = 1 + 1 + 1 = 3
```

### Path 2

```text
R1 -> R3 -> R4 -> LAN 4

Total Cost = 1 + 1 + 1 = 3
```

Since both paths have the same accumulated cost, OSPF installed two next-hop entries in the routing table.

### R1 Routing Table

```text
O 192.168.40.0/24 [110/3] via 10.0.12.2
                  [110/3] via 10.0.13.2
```

| Parameter | Value |
|---|---|
| Destination | 192.168.40.0/24 |
| Administrative Distance | 110 |
| OSPF Cost | 3 |
| Primary Next-Hop | 10.0.12.2 |
| Additional Equal-Cost Next-Hop | 10.0.13.2 |
| Installed Equal-Cost Paths | 2 |

Both next-hops are eligible for equal-cost forwarding.

This result demonstrates OSPF's ability to install multiple paths toward the same destination when their routing costs are equal.

## 12. Routing Table Verification

The following command was used to verify dynamically learned OSPF routes:

```cisco
show ip route ospf
```

The routing table of R1 contained the following learned destinations:

| Destination | AD | Cost | Next-Hop |
|---|---|---|---|
| 10.0.24.0/30 | 110 | 2 | 10.0.12.2 |
| 10.0.34.0/30 | 110 | 2 | 10.0.13.2 |
| 192.168.20.0/24 | 110 | 2 | 10.0.12.2 |
| 192.168.30.0/24 | 110 | 2 | 10.0.13.2 |
| 192.168.40.0/24 | 110 | 3 | 10.0.12.2 |
| 192.168.40.0/24 | 110 | 3 | 10.0.13.2 |

The letter O identifies OSPF intra-area routes in the Cisco IOS routing table.

The values inside the brackets represent:

```text
[Administrative Distance / Routing Metric]
```

## 13. Link-State Database Verification

The OSPF Link-State Database was inspected using:

```cisco
show ip ospf database
```

The captured databases contained eight LSAs within Area 0:

- Four Type 1 Router LSAs.
- Four Type 2 Network LSAs.

### Type 1 - Router LSAs

Router LSAs describe the participating routers and their links within the OSPF area.

| Link ID | Advertising Router | Link Count |
|---|---|---|
| 1.1.1.1 | 1.1.1.1 | 3 |
| 2.2.2.2 | 2.2.2.2 | 3 |
| 3.3.3.3 | 3.3.3.3 | 3 |
| 4.4.4.4 | 4.4.4.4 | 3 |

### Type 2 - Network LSAs

Network LSAs describe multiaccess transit networks and are originated by their Designated Routers.

| Link ID | Advertising Router | Transit Network |
|---|---|---|
| 10.0.12.1 | 1.1.1.1 | 10.0.12.0/30 |
| 10.0.13.1 | 1.1.1.1 | 10.0.13.0/30 |
| 10.0.24.1 | 2.2.2.2 | 10.0.24.0/30 |
| 10.0.34.1 | 3.3.3.3 | 10.0.34.0/30 |

### LSDB Summary

| Router | Router LSAs | Network LSAs | Total |
|---|---|---|---|
| R1 | 4 | 4 | 8 |
| R2 | 4 | 4 | 8 |
| R3 | 4 | 4 | 8 |
| R4 | 4 | 4 | 8 |

The routers learned the same set of LSA identifiers within Area 0.

Some LSA sequence numbers and checksums differed in the earlier R1 capture, which is consistent with screenshots collected at different times.

Each router independently executes the Shortest Path First algorithm to calculate its own routing paths using the LSDB.

## 14. OSPF Interface Verification

The following command was used to inspect OSPF-enabled interfaces:

```cisco
show ip ospf interface brief
```

The output was used to identify:

- OSPF Process ID.
- OSPF Area ID.
- Interface IPv4 address and subnet mask.
- OSPF interface cost.
- DR and BDR interface states.
- Neighbor counters.

All participating interfaces displayed a cost of 1.

The captured interface outputs included neighbor counters of 0/0; therefore, simultaneous final FULL adjacency verification remains an additional validation task.

## 15. Connectivity Testing

ICMP connectivity tests were performed from PC1 toward remote LANs.

| Source | Destination | Replies | Reachability |
|---|---|---|---|
| PC1 | 192.168.20.10 | 3/4 | Successful |
| PC1 | 192.168.30.10 | 3/4 | Successful |
| PC1 | 192.168.40.10 | 3/4 | Successful |

The initial ICMP request timed out in each captured test.

This behavior is consistent with initial ARP resolution in Packet Tracer, although additional testing would be necessary to confirm the exact cause.

The subsequent successful replies demonstrated inter-LAN reachability through OSPF.

## 16. Verification Commands

The following Cisco IOS commands were used throughout this laboratory:

```cisco
show ip interface brief
show ip protocols
show ip ospf
show ip ospf neighbor
show ip ospf database
show ip ospf interface brief
show ip route
show ip route ospf
ping
write memory
```

## 17. Laboratory Results

- [x] IPv4 addressing implementation.
- [x] Redundant network topology.
- [x] OSPFv2 Single-Area configuration.
- [x] Unique Router IDs.
- [x] Different OSPF Process IDs.
- [x] Passive interface implementation.
- [x] OSPF FULL adjacency evidence.
- [x] Dynamic route learning.
- [x] Link-State Database inspection.
- [x] Type 1 and Type 2 LSA identification.
- [x] OSPF interface cost verification.
- [x] Equal-Cost Multi-Path verification.
- [x] Inter-LAN reachability from PC1.
- [ ] Complete end-to-end connectivity matrix.
- [ ] Simultaneous final adjacency verification.
- [ ] Link failure and convergence testing.
- [ ] Link recovery testing.

## 18. Technical Documentation

The complete laboratory report includes the original Cisco Packet Tracer screenshots, configuration evidence, routing tables, LSDB inspection, metric analysis, and connectivity tests.

[Download the complete laboratory report (PDF)](./15-OSPFv2-Single-Area-ECMP.pdf)

## 19. Skills Developed

- Dynamic Routing
- OSPFv2
- Link-State Routing
- IPv4 Addressing
- Wildcard Masks
- Cisco IOS Configuration
- OSPF Neighbor Relationships
- Link-State Database Analysis
- LSA Identification
- SPF Algorithm Fundamentals
- Routing Table Analysis
- ECMP
- Network Redundancy
- Network Troubleshooting
- Technical Documentation

## 20. Conclusion

This laboratory successfully demonstrated the fundamental operation of OSPFv2 in a single-area enterprise network.

The implementation provided practical experience with dynamic route advertisement, neighbor establishment, passive interfaces, Link-State Database inspection, and OSPF path selection.

The verification of two equal-cost routes toward the same destination demonstrated how OSPF supports multiple forwarding paths within a redundant network topology.

This laboratory also reinforced the differences between Distance Vector and Link-State routing protocols, providing a strong foundation for advanced OSPF concepts, network convergence, and enterprise routing design.

## Author

**Carlos Saul Villabona Pinilla**

Systems Engineering Student | Cybersecurity Enthusiast

Cisco CCNA 200-301 Candidate

GitHub: [Saulcs-hub](https://github.com/Saulcs-hub)

---

**CCNA 200-301 Networking Labs - Laboratory 15**
