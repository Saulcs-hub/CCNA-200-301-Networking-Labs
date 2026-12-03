
# Lab 14 - EIGRP Dynamic Routing & Unequal-Cost Load Balancing

## 1. Overview

This lab demonstrates the implementation of Enhanced Interior Gateway Routing Protocol (EIGRP) in a redundant multi-router IPv4 network.

The main objective is to understand how EIGRP establishes neighbor relationships, calculates composite routing metrics, selects optimal paths using DUAL, and performs both equal-cost and unequal-cost load balancing.

This laboratory builds upon Lab 13, replacing RIPv2 with EIGRP while maintaining the existing network topology and IPv4 addressing plan.

The network was configured and tested using Cisco Packet Tracer as part of my CCNA 200-301 certification preparation.

## 2. Lab Objectives

- Migrate from RIPv2 to EIGRP.
- Implement EIGRP using Autonomous System 100.
- Configure manual Router IDs.
- Apply wildcard masks to network statements.
- Configure passive interfaces.
- Establish and verify EIGRP neighbor relationships.
- Analyze the EIGRP Neighbor Table.
- Analyze the EIGRP Topology Table.
- Verify dynamically learned routes.
- Implement Equal-Cost Multi-Path (ECMP).
- Modify interface delay to influence route selection.
- Identify Successor and Feasible Successor routes.
- Understand Feasible Distance and Reported Distance.
- Apply the Feasibility Condition.
- Configure variance for unequal-cost load balancing.
- Verify end-to-end IPv4 connectivity.

## 3. Technologies and Protocols

- Cisco IOS
- Cisco Packet Tracer
- IPv4
- EIGRP
- Advanced Distance Vector Routing
- DUAL
- ECMP
- Unequal-Cost Load Balancing
- Wildcard Masks
- Ethernet
- ICMP

## 4. Network Topology

The network consists of four Cisco routers interconnected through a redundant Layer 3 topology.

All routers belong to EIGRP Autonomous System 100.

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

| Router | Interface | IPv4 Address | Prefix |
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

## 6. EIGRP Protocol Fundamentals

Enhanced Interior Gateway Routing Protocol (EIGRP) is an Interior Gateway Protocol (IGP) classified as an Advanced Distance Vector routing protocol.

Unlike RIP, which uses hop count as its routing metric, EIGRP uses a composite metric based on minimum bandwidth and cumulative delay by default.

EIGRP uses the Diffusing Update Algorithm (DUAL) to calculate loop-free routing paths and efficiently react to topology changes.

### Protocol Characteristics

| Characteristic | Value |
|----------------|-------|
| Protocol | EIGRP |
| Protocol Category | IGP |
| Algorithm Type | Advanced Distance Vector |
| Path Selection Algorithm | DUAL |
| Default Metric | Bandwidth and Delay |
| Internal Administrative Distance | 90 |
| External Administrative Distance | 170 |
| Default Maximum Hop Count | 100 |
| IPv4 Multicast Address | 224.0.0.10 |
| IP Protocol Number | 88 |
| VLSM and CIDR Support | Yes |
| Equal-Cost Load Balancing | Supported |
| Unequal-Cost Load Balancing | Supported |
| Default Variance | 1 |
| Default Maximum Paths in Lab | 4 |

### EIGRP Metric Components

By default, EIGRP calculates its metric using:

- The minimum configured bandwidth along the path.
- The cumulative interface delay along the path.

The default K-values observed in this laboratory were:

```text
K1 = 1
K2 = 0
K3 = 1
K4 = 0
K5 = 0
```

These values enable bandwidth and delay as the default metric components.

### EIGRP Terminology

| Term | Description |
|------|-------------|
| Successor | Best path toward a destination |
| Feasible Successor | Alternative loop-free path satisfying the Feasibility Condition |
| Feasible Distance (FD) | DUAL reference metric toward a destination |
| Reported Distance (RD) | Metric advertised by a neighboring router |
| Feasibility Condition | Alternative RD must be lower than the destination FD |
| Variance | Metric multiplier for unequal-cost load balancing |
| ECMP | Equal-Cost Multi-Path |

## 7. Migration from RIP to EIGRP

The previous RIPv2 routing process was removed from all four routers.

```cisco
configure terminal
no router rip
end
```

The existing interface configurations and IPv4 addressing plan were preserved.

EIGRP was then implemented as the new dynamic routing protocol.

## 8. Autonomous System and Router IDs

All routers were configured using EIGRP Autonomous System 100.

| Router | EIGRP AS | Router ID |
|--------|----------|-----------|
| R1 | 100 | 1.1.1.1 |
| R2 | 100 | 2.2.2.2 |
| R3 | 100 | 3.3.3.3 |
| R4 | 100 | 4.4.4.4 |

Neighboring routers must use matching EIGRP AS numbers to establish an adjacency between their EIGRP processes.

Router IDs were manually configured to provide consistent and identifiable router identities.

### Router ID Selection Order

1. Manually configured Router ID.
2. Highest IPv4 address on a loopback interface.
3. Highest eligible IPv4 address on a physical interface.

## 9. Wildcard Masks

Wildcard masks were used to precisely identify the interfaces participating in EIGRP.

| Prefix | Subnet Mask | Wildcard Mask |
|--------|-------------|---------------|
| /24 | 255.255.255.0 | 0.0.0.255 |
| /30 | 255.255.255.252 | 0.0.0.3 |

A wildcard bit of 0 indicates that the corresponding bit must match.

A wildcard bit of 1 indicates that the corresponding bit can vary.

For example:

```cisco
network 10.0.12.0 0.0.0.3
```

This statement enables EIGRP on local interfaces whose IPv4 addresses match the specified range.

The network command activates EIGRP on matching interfaces rather than manually creating routes toward remote networks.

## 10. EIGRP Configuration

### Router R1

```cisco
enable
configure terminal

router eigrp 100
 eigrp router-id 1.1.1.1
 no auto-summary
 network 10.0.12.0 0.0.0.3
 network 10.0.13.0 0.0.0.3
 network 192.168.1.0 0.0.0.255
 passive-interface GigabitEthernet0/2

end
write memory
```

### Router R2

```cisco
enable
configure terminal

router eigrp 100
 eigrp router-id 2.2.2.2
 no auto-summary
 network 10.0.12.0 0.0.0.3
 network 10.0.24.0 0.0.0.3

end
write memory
```

### Router R3

```cisco
enable
configure terminal

router eigrp 100
 eigrp router-id 3.3.3.3
 no auto-summary
 network 10.0.13.0 0.0.0.3
 network 10.0.34.0 0.0.0.3

end
write memory
```

### Router R4

```cisco
enable
configure terminal

router eigrp 100
 eigrp router-id 4.4.4.4
 no auto-summary
 network 10.0.24.0 0.0.0.3
 network 10.0.34.0 0.0.0.3
 network 192.168.4.0 0.0.0.255
 passive-interface GigabitEthernet0/2

end
write memory
```

## 11. Passive Interface Configuration

Passive interfaces were configured on R1 and R4 because their GigabitEthernet0/2 interfaces connect to end-user LANs rather than neighboring routers.

```cisco
passive-interface GigabitEthernet0/2
```

This configuration prevents EIGRP neighbor discovery and adjacency formation through the LAN-facing interfaces while allowing their network prefixes to be advertised through other EIGRP-enabled interfaces.

## 12. EIGRP Neighbor Table

The following command was used to verify EIGRP adjacencies:

```cisco
show ip eigrp neighbors
```

### R1 Neighbor Relationships

| Neighbor | IP Address | Local Interface |
|----------|------------|-----------------|
| R2 | 10.0.12.2 | GigabitEthernet0/0 |
| R3 | 10.0.13.2 | GigabitEthernet0/1 |

R1 successfully established two EIGRP adjacencies within Autonomous System 100.

The protocol also generated adjacency notifications:

```text
%DUAL-5-NBRCHANGE: IP-EIGRP 100:
Neighbor 10.0.12.2 (GigabitEthernet0/0)
is up: new adjacency
```

## 13. EIGRP Routing Table Verification

The following command was used to analyze dynamically learned routes:

```cisco
show ip route
```

### Routing Table Codes

| Code | Description |
|------|-------------|
| C | Directly Connected |
| L | Local Route |
| D | EIGRP Internal |
| EX | EIGRP External |

### Router R1

```text
D 10.0.24.0/30 [90/3072] via 10.0.12.2
D 10.0.34.0/30 [90/3072] via 10.0.13.2

D 192.168.4.0/24 [90/3328] via 10.0.12.2
                 [90/3328] via 10.0.13.2
```

### Router R2

```text
D 10.0.13.0/30 [90/3072] via 10.0.12.1
D 10.0.34.0/30 [90/3072] via 10.0.24.2
D 192.168.1.0/24 [90/3072] via 10.0.12.1
D 192.168.4.0/24 [90/3072] via 10.0.24.2
```

### Router R3

```text
D 10.0.12.0/30 [90/3072] via 10.0.13.1
D 10.0.24.0/30 [90/3072] via 10.0.34.2
D 192.168.1.0/24 [90/3072] via 10.0.13.1
D 192.168.4.0/24 [90/3072] via 10.0.34.2
```

### Router R4

```text
D 10.0.12.0/30 [90/3072] via 10.0.24.1
D 10.0.13.0/30 [90/3072] via 10.0.34.1

D 192.168.1.0/24 [90/3328] via 10.0.24.1
                 [90/3328] via 10.0.34.1
```

The routing tables confirmed that all four routers successfully learned remote networks through EIGRP.

## 14. Initial Equal-Cost Multi-Path (ECMP)

Initially, both paths from R1 toward LAN 4 had identical EIGRP metrics.

| Parameter | Path A | Path B |
|-----------|--------|--------|
| Path | R1-R2-R4 | R1-R3-R4 |
| Next Hop | 10.0.12.2 | 10.0.13.2 |
| Administrative Distance | 90 | 90 |
| Total Metric | 3328 | 3328 |
| Reported Distance | 3072 | 3072 |
| Installed | Yes | Yes |

The EIGRP topology table was verified using:

```cisco
show ip eigrp topology
```

Observed output:

```text
P 192.168.4.0/24, 2 successors, FD is 3328
 via 10.0.12.2 (3328/3072), GigabitEthernet0/0
 via 10.0.13.2 (3328/3072), GigabitEthernet0/1
```

Both paths were selected as Successors because they had identical lowest metrics.

This enabled Equal-Cost Multi-Path routing.

The Passive state, represented by P, indicates that the destination is in a stable routing state.

It is unrelated to the passive-interface configuration command.

## 15. EIGRP Metric Manipulation

To demonstrate EIGRP path selection, the delay parameter on R1's GigabitEthernet0/1 interface was modified.

This interface connects R1 to R3.

```cisco
configure terminal

interface GigabitEthernet0/1
 delay 10

end
```

The delay command uses units of tens of microseconds.

Therefore, delay 10 configures an interface delay parameter of 100 microseconds.

This modification influences the EIGRP metric calculation without physically introducing additional packet transmission latency.

### Metric Comparison

| Parameter | Before | After |
|-----------|--------|-------|
| Total Metric via R2 | 3328 | 3328 |
| Total Metric via R3 | 3328 | 5632 |
| Reported Distance via R2 | 3072 | 3072 |
| Reported Distance via R3 | 3072 | 3072 |
| Destination FD | 3328 | 3328 |
| Number of Successors | 2 | 1 |

The local metric calculated by R1 increased for the path through R3.

However, R3's Reported Distance remained unchanged because its own path toward LAN 4 was not modified.

## 16. Successor and Feasible Successor Analysis

After modifying the interface delay, the following EIGRP topology table entry was observed:

```text
P 192.168.4.0/24, 1 successors, FD is 3328
 via 10.0.12.2 (3328/3072), GigabitEthernet0/0
 via 10.0.13.2 (5632/3072), GigabitEthernet0/1
```

### Successor

R2 was selected as the Successor because its calculated metric was lower.

```text
3328 < 5632
```

### Feasible Successor

R3 was identified as a Feasible Successor because its Reported Distance satisfied the Feasibility Condition.

```text
RD alternative < FD
3072 < 3328
```

### Final Path Roles with Variance 1

| Parameter | Via R2 | Via R3 |
|-----------|--------|--------|
| Next Hop | 10.0.12.2 | 10.0.13.2 |
| Total Metric | 3328 | 5632 |
| Reported Distance | 3072 | 3072 |
| Role | Successor | Feasible Successor |
| Primary Routing Path | Yes | No |
| Feasibility Condition | Satisfied | Satisfied |

The Feasibility Condition allows EIGRP to identify an alternative path that is guaranteed to be loop-free under this criterion.

## 17. Additional Path Selection Observation

The delay modification also influenced the route toward network 10.0.34.0/30.

Observed topology table:

```text
P 10.0.34.0/30, 1 successors, FD is 3328
 via 10.0.12.2 (3328/3072), GigabitEthernet0/0
 via 10.0.13.2 (5376/2816), GigabitEthernet0/1
```

EIGRP selected the path through R2 despite the alternative through R3 requiring fewer router hops.

This demonstrated that EIGRP does not select paths based exclusively on hop count.

A path containing additional router hops may be preferred when its composite metric is lower.

## 18. Unequal-Cost Load Balancing

Unlike RIP, EIGRP supports load balancing across eligible routes with different metrics.

This functionality is controlled through the variance command.

### Variance Calculation

The destination FD was 3328.

The alternative path metric was 5632.

The Feasibility Condition was already satisfied:

```text
3072 < 3328
```

Using variance 2:

```text
3328 x 2 = 6656

5632 < 6656
```

The alternative route was eligible for unequal-cost load balancing.

### Variance Configuration

On R1:

```cisco
configure terminal

router eigrp 100
 variance 2

end
```

Variance does not override the Feasibility Condition.

An alternative route must satisfy the Feasibility Condition before it can participate in unequal-cost load balancing.

## 19. Unequal-Cost Load Balancing Verification

The routing table was verified again:

```cisco
show ip route
```

### Destination: 192.168.4.0/24

Observed output:

```text
D 192.168.4.0/24 [90/3328] via 10.0.12.2
                 [90/5632] via 10.0.13.2
```

### Destination: 10.0.34.0/30

Observed output:

```text
D 10.0.34.0/30 [90/3328] via 10.0.12.2
                [90/5376] via 10.0.13.2
```

Both destinations now had multiple installed routes with different EIGRP metrics.

### Protocol Verification

```cisco
show ip protocols
```

The output confirmed:

```text
Routing Protocol is "eigrp 100"

Router-ID: 1.1.1.1

Distance: internal 90 external 170
Maximum path: 4
Maximum hopcount 100
Maximum metric variance 2

Automatic Summarization: disabled
```

The topology table displayed two successors for both affected destination networks after variance was applied.

The simultaneous installation of routes with different metrics confirmed the successful configuration of unequal-cost load balancing.

Actual traffic distribution ratios were not measured.

## 20. Connectivity Testing

End-to-end connectivity was tested from PC1 to PC4 after modifying the interface delay and before configuring variance 2.

```bash
ping 192.168.4.10
```

Observed result:

```text
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125

Packets: Sent = 4, Received = 4, Lost = 0
```

### Test Results

| Parameter | Result |
|-----------|--------|
| Source | PC1 |
| Destination | PC4 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Connectivity | Successful |

The connectivity test demonstrated that end-to-end communication remained operational after the EIGRP metric modification.

A separate connectivity test after configuring variance was not recorded.

## 21. RIP vs EIGRP Comparison

| Characteristic | RIP | EIGRP |
|----------------|-----|-------|
| Protocol Type | IGP | IGP |
| Algorithm | Distance Vector | Advanced Distance Vector |
| Default Internal AD | 120 | 90 |
| Metric | Hop Count | Bandwidth and Delay |
| Default Maximum Hop Count | 15 | 100 |
| IPv4 Multicast | 224.0.0.9 | 224.0.0.10 |
| ECMP | Supported | Supported |
| Unequal-Cost Load Balancing | Not Supported | Supported |
| Neighbor Table | No Formal Adjacency Table | Supported |
| Topology Table | No EIGRP-Style Table | Supported |
| Convergence | Generally Slower | Generally Faster |

This laboratory demonstrated the practical differences between RIP and EIGRP, particularly in metric calculation, path selection, and load balancing capabilities.

## 22. Verification Commands

```cisco
show ip route
show ip protocols
show ip eigrp neighbors
show ip eigrp topology
show interfaces GigabitEthernet0/1
```

### Configuration Commands Practiced

```cisco
no router rip
router eigrp 100
eigrp router-id
network
no auto-summary
passive-interface
delay 10
variance 2
write memory
```

## 23. Lab Results

- Successfully migrated from RIPv2 to EIGRP.
- Implemented EIGRP Autonomous System 100.
- Configured unique Router IDs.
- Applied wildcard masks.
- Configured passive LAN interfaces.
- Verified EIGRP neighbor relationships.
- Analyzed EIGRP routing and topology tables.
- Verified initial Equal-Cost Multi-Path routing.
- Modified interface delay to influence route selection.
- Identified Successor and Feasible Successor routes.
- Verified the Feasibility Condition.
- Configured variance 2.
- Verified the installation of unequal-cost routes.
- Achieved successful ICMP connectivity with 0% packet loss before variance configuration.

Link failure recovery and traffic distribution measurements were outside the experimental scope of this laboratory.

## 24. Key Takeaways

Through this laboratory, I developed a practical understanding of EIGRP as an Advanced Distance Vector routing protocol.

I learned how bandwidth and delay influence route selection and how EIGRP uses DUAL to identify optimal and feasible alternative paths.

The interface delay modification demonstrated the difference between locally calculated metrics and Reported Distance.

The implementation of variance demonstrated how EIGRP can install multiple eligible routes with different metrics.

This exercise also reinforced my understanding of administrative distance, wildcard masks, Autonomous System numbers, Router IDs, and routing protocol verification.

## 25. Conclusion

The EIGRP implementation successfully established dynamic routing across a redundant four-router network.

Initial ECMP routing was verified, followed by controlled metric manipulation to distinguish the Successor from the Feasible Successor.

The configuration of variance 2 successfully demonstrated the installation of unequal-cost routes in the routing table.

This laboratory strengthens my practical knowledge of dynamic routing, Cisco IOS configuration, Layer 3 network design, metric manipulation, and routing protocol analysis as part of my CCNA 200-301 certification journey.

## 26. Lab Environment

- Simulator: Cisco Packet Tracer
- Routers: Cisco 2911
- Switches: Cisco 2960
- Certification Track: Cisco CCNA 200-301
- Category: Dynamic Routing
- Difficulty: Intermediate
- Lab Status: Completed

## 27. Technical References

- Jeremy's IT Lab - CCNA Day 24: Introduction to Dynamic Routing
- Jeremy's IT Lab - CCNA Day 25: RIP & EIGRP
- Jeremy's IT Lab - EIGRP Extra Slides
- Cisco IOS command-line verification and Packet Tracer lab results

## Author

**Saul V. | Developer**

Systems Engineering Student | Networking & Cybersecurity Enthusiast

CCNA 200-301 Networking Labs Portfolio
