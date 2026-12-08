# Lab 16 — Enterprise Multisite Network Infrastructure

## CCNA 200-301 Networking Labs

![Network Topology](topology.png)

## Project Overview

This laboratory focuses on the design and implementation of a multisite enterprise network using Cisco Packet Tracer.

The fictional company **Nexora Enterprise** operates across three locations in Colombia:

- Bucaramanga — Headquarters (HQ)
- Bogotá — Branch Office 1
- Medellín — Branch Office 2

The main objective was to integrate multiple Layer 2 and Layer 3 networking technologies into a single enterprise infrastructure, emphasizing scalability, network segmentation, redundancy, dynamic routing, and troubleshooting.

## Technologies and Protocols

| Technology | Purpose |
|---|---|
| VLANs | Logical network segmentation |
| IEEE 802.1Q | VLAN trunking |
| Router-on-a-Stick | Inter-VLAN routing |
| Rapid PVST+ | Layer 2 loop prevention |
| LACP | Standards-based link aggregation |
| PAgP | Cisco proprietary link aggregation |
| OSPFv2 | Dynamic IPv4 routing |
| OSPF Cost | Path selection and traffic optimization |
| PortFast | Rapid access-port initialization |
| BPDU Guard | Layer 2 edge protection |
| Passive Interfaces | OSPF neighbor control |
| IPv4 Subnetting | Structured IP addressing |
| ICMP | Connectivity verification |

## Network Architecture

The infrastructure consists of:

- 4 Cisco routers.
- 8 Cisco Layer 2 switches.
- 3 geographically separated corporate sites.
- 6 WAN connections.
- 3 Router-on-a-Stick implementations.
- 3 designed EtherChannel groups.
- 16 addressed LAN subnets.
- A centralized corporate server.
- A single-area OSPF backbone.

The headquarters uses a redundant access and distribution architecture, while the branch offices use smaller switching infrastructures connected through EtherChannel.

## VLAN and IPv4 Addressing Plan

| VLAN | Department | Bucaramanga | Bogotá | Medellín |
|---|---|---|---|---|
| 10 | Administration | 10.1.10.0/24 | 10.2.10.0/24 | 10.3.10.0/24 |
| 20 | Finance | 10.1.20.0/24 | 10.2.20.0/24 | 10.3.20.0/24 |
| 30 | Technology | 10.1.30.0/24 | 10.2.30.0/24 | 10.3.30.0/24 |
| 40 | Guests | 10.1.40.0/24 | 10.2.40.0/24 | 10.3.40.0/24 |
| 50 | Servers | 10.1.50.0/24 | N/A | N/A |
| 99 | Management | 10.1.99.0/24 | 10.2.99.0/24 | 10.3.99.0/24 |
| 998 | Native | No IP | No IP | No IP |
| 999 | Parking Lot | No IP | No IP | No IP |

The addressing architecture follows a hierarchical structure:

`10.<site-ID>.<VLAN-ID>.0/24`

The first usable IPv4 address of each subnet is reserved for its default gateway.

## Layer 2 Switching

The switching infrastructure was designed to support:

- Department-based VLAN segmentation.
- Static access-port assignments.
- IEEE 802.1Q trunk links.
- Restricted allowed VLAN lists.
- A dedicated native VLAN.
- Management interfaces using VLAN 99.
- Disabled unused ports assigned to a parking-lot VLAN.
- Descriptive interface names.

## EtherChannel

Link aggregation was incorporated to increase aggregate bandwidth and provide physical link redundancy.

| Location | Port-Channel | Protocol | Physical Links |
|---|---|---|---|
| Bucaramanga | Po1 | LACP | 2 |
| Bogotá | Po2 | LACP | 3 |
| Medellín | Po3 | PAgP | 2 |

The aggregation design uses both standards-based and Cisco proprietary negotiation protocols.

EtherChannel allows multiple physical interfaces to operate as a single logical Layer 2 interface, simplifying Spanning Tree calculations.

## Rapid PVST+

Rapid PVST+ was incorporated to prevent Layer 2 loops and provide redundant forwarding paths.

The headquarters architecture includes redundant connections between access and distribution switches.

The intended design distributes Root Bridge responsibilities across the distribution switches for different VLANs.

PortFast and BPDU Guard were also configured on documented host-facing access ports to improve edge-port behavior and protect the spanning-tree topology.

## Router-on-a-Stick

Each corporate site uses a dedicated router for inter-VLAN routing.

IEEE 802.1Q subinterfaces provide default gateways for the corresponding VLANs.

The headquarters router includes gateways for Administration, Finance, Technology, Guests, Servers, and Management.

The native VLAN is configured without an IPv4 address.

## OSPFv2 Dynamic Routing

The corporate WAN operates using single-area OSPFv2.

- OSPF Area: 0
- Administrative Distance: 110
- Routing Algorithm: SPF / Dijkstra
- Routing Metric: Cost
- Four unique Router IDs
- Six independent WAN links

### Router IDs

| Router | Role | Router ID |
|---|---|---|
| R1 | Bucaramanga HQ | 1.1.1.1 |
| R2 | Bogotá | 2.2.2.2 |
| R3 | Medellín | 3.3.3.3 |
| R4 | Core Transit Router | 4.4.4.4 |

### WAN Addressing

| Link | Network |
|---|---|
| R1 - R2 | 10.255.12.0/30 |
| R1 - R3 | 10.255.13.0/30 |
| R1 - R4 | 10.255.14.0/30 |
| R2 - R3 | 10.255.23.0/30 |
| R2 - R4 | 10.255.24.0/30 |
| R3 - R4 | 10.255.34.0/30 |

## OSPF Neighbor Adjacencies

During the implementation, different OSPF neighbor states were observed, including:

- 2-Way
- Loading
- Full

The R4-CORE router successfully established full adjacencies with the three site routers.

OSPF database synchronization was verified through the Link State Database, which displayed Router-LSAs corresponding to all four routers.

The documentation also includes neighbor outputs consistent with broadcast and point-to-point OSPF network behavior.

## OSPF Cost Manipulation

Manual OSPF interface costs were configured to influence routing decisions and prioritize the core router as a transit path.

| WAN Link | Configured Cost |
|---|---:|
| R1 - R2 | 30 |
| R1 - R3 | 30 |
| R2 - R3 | 30 |
| R1 - R4 | 5 |
| R2 - R4 | 5 |
| R3 - R4 | 5 |

The intended routing policy is to prioritize communication through R4 while retaining direct links as alternative paths.

Preferred path example:

`R1 → R4 → R2`

WAN transit cost:

`5 + 5 = 10`

Alternative direct path:

`R1 → R2`

WAN transit cost:

`30`

The destination network interface cost must also be included when calculating the complete OSPF route metric.

## Verification and Troubleshooting

The laboratory involved inspecting and validating several networking components using Cisco IOS verification commands.

| Verification Command | Purpose |
|---|---|
| `show vlan brief` | Verify VLAN assignments |
| `show interfaces trunk` | Inspect trunk configuration |
| `show interfaces status` | Verify switch port status |
| `show etherchannel summary` | Inspect link aggregation |
| `show spanning-tree` | Analyze STP topology |
| `show ip interface brief` | Verify IPv4 interfaces |
| `show ip ospf neighbor` | Inspect OSPF adjacencies |
| `show ip ospf database` | Inspect the LSDB |
| `show ip route ospf` | Inspect OSPF routes |
| `ping` | Test network connectivity |

## Results

The supplied implementation evidence demonstrates:

- VLAN creation and access-port configuration.
- Trunk and EtherChannel configuration.
- Management VLAN implementation.
- Rapid PVST+ configuration.
- PortFast and BPDU Guard configuration.
- Operational Router-on-a-Stick subinterfaces at headquarters.
- Three full OSPF neighbor adjacencies on R4.
- OSPF Link State Database synchronization.
- Manual OSPF cost configuration.
- Cross-site IPv4 connectivity between Bucaramanga and Bogotá.

The final recorded cross-site ICMP test received three successful replies out of four requests.

Complete failover testing, all-VLAN connectivity validation, and ECMP verification are outside the verified results of this documentation.

## Skills Developed

Through this project, I strengthened my practical knowledge in:

- Enterprise network architecture.
- Layer 2 and Layer 3 integration.
- VLAN segmentation and network management.
- Link aggregation.
- Spanning Tree redundancy.
- Inter-VLAN routing.
- OSPF neighbor formation and database synchronization.
- Dynamic routing and metric manipulation.
- Network troubleshooting.
- Technical documentation.

## Project Files

- [Technical Documentation (PDF)](Lab-16-Nexora-Enterprise-Multisite-Network.pdf)
- [Cisco Packet Tracer Lab](Nexora-Enterprise-Network.pkt)
- [Network Topology](topology.png)

## Future Improvements

Potential extensions to this infrastructure include:

- HSRP gateway redundancy.
- Access Control Lists.
- DHCP and DNS services.
- Network monitoring.
- Complete redundancy and convergence testing.
- Network security hardening.
- Automated configuration backups.

## Conclusion

This laboratory represents an integrated enterprise networking implementation that combines multiple technologies studied throughout my CCNA preparation.

Rather than configuring individual protocols independently, this project required understanding how switching, routing, network segmentation, redundancy, and troubleshooting interact within a complete network infrastructure.

## Author

**Saúl Villabona**

Systems Engineering Student | Networking & Cybersecurity Enthusiast

CCNA 200-301 Preparation

GitHub: [Saulcs-hub](https://github.com/Saulcs-hub)
