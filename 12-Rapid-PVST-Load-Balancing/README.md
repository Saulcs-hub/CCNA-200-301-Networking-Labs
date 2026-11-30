# Lab 12 - Rapid PVST+ Load Balancing

## Overview

Four Cisco Catalyst 2960 switches and six hosts form a redundant
two-tier Layer 2 topology.

VLANs 10 and 30 prefer DSW1 as their Root Bridge, while VLANs 20
and 99 prefer DSW2.

The objective is VLAN-specific path distribution rather than
per-flow load balancing.

This laboratory also incorporates Layer 2 security practices,
including a dedicated parking VLAN and administrative shutdown
of unused interfaces.

## Objectives

- Implement Rapid PVST+ in a redundant enterprise topology.
- Configure independent Root Bridges for different VLANs.
- Analyze Spanning Tree port roles and states.
- Calculate Root Path Costs.
- Understand Spanning Tree tie-breaking mechanisms.
- Configure IEEE 802.1Q trunk links.
- Implement VLAN segmentation.
- Configure a dedicated native VLAN.
- Implement Layer 2 hardening.
- Verify end-to-end connectivity.
- Identify and troubleshoot unexpected STP behavior.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Cisco Catalyst 2960
- IEEE 802.1w
- IEEE 802.1Q
- Rapid PVST+
- VLANs and Trunking
- BPDU Guard
- PortFast
- Dynamic Trunking Protocol (DTP)
- Cisco Discovery Protocol (CDP)
- ICMP

## Network Topology

```text
             DISTRIBUTION LAYER

         DSW1----------------DSW2
           | \                / |
           |   \            /   |
           |     \        /     |
           |       \    /       |
           |         X          |
           |       /   \        |
           |     /       \      |
           |   /           \    |
         ASW1                ASW2

               ACCESS LAYER

       /   |   \           /   |   \
     PC0  PC1  PC2       PC3  PC4  PC5

     V10  V20  V30       V10  V20  V30
```

## Physical Connections

| Device A | Interface | Device B | Interface |
|----------|-----------|----------|-----------|
| DSW1 | Fa0/1 | DSW2 | Fa0/1 |
| DSW1 | Gi0/1 | ASW1 | Gi0/1 |
| DSW1 | Gi0/2 | ASW2 | Gi0/1 |
| DSW2 | Gi0/1 | ASW1 | Gi0/2 |
| DSW2 | Gi0/2 | ASW2 | Gi0/2 |
| ASW1 | Fa0/10 | PC0 | Fa0 |
| ASW1 | Fa0/11 | PC1 | Fa0 |
| ASW1 | Fa0/12 | PC2 | Fa0 |
| ASW2 | Fa0/10 | PC3 | Fa0 |
| ASW2 | Fa0/11 | PC4 | Fa0 |
| ASW2 | Fa0/12 | PC5 | Fa0 |

## VLAN Configuration

| VLAN ID | Name | Purpose |
|---------|------|---------|
| 10 | ADMIN | Administration Department |
| 20 | IT | Information Technology Department |
| 30 | USERS | General Users |
| 99 | NATIVE | Dedicated Native VLAN |
| 998 | PARKING | Unused Switch Interfaces |

VLAN 998 is not included in the allowed VLAN list of
the trunk interfaces.

## IP Addressing Table

| Device | Switch | VLAN | IP Address | Subnet Mask |
|--------|--------|------|------------|-------------|
| PC0 | ASW1 | 10 | 192.168.10.10 | 255.255.255.0 |
| PC1 | ASW1 | 20 | 192.168.20.10 | 255.255.255.0 |
| PC2 | ASW1 | 30 | 192.168.30.10 | 255.255.255.0 |
| PC3 | ASW2 | 10 | 192.168.10.20 | 255.255.255.0 |
| PC4 | ASW2 | 20 | 192.168.20.20 | 255.255.255.0 |
| PC5 | ASW2 | 30 | 192.168.30.20 | 255.255.255.0 |

No default gateway is required for communication within
the same VLAN and IPv4 subnet.

Inter-VLAN routing is outside the scope of this laboratory.

## Network Architecture

The network follows a two-tier hierarchical design.

### Distribution Layer

- DSW1
- DSW2

The distribution switches provide redundant Layer 2 paths
and serve as the preferred Root Bridges.

### Access Layer

- ASW1
- ASW2

The access switches provide connectivity to end devices
and redundant uplinks toward both distribution switches.

## Bridge Priority Configuration

| Switch | VLAN 10 | VLAN 20 | VLAN 30 | VLAN 99 |
|--------|---------|---------|---------|---------|
| DSW1 | 4096 | 8192 | 4096 | 8192 |
| DSW2 | 8192 | 4096 | 8192 | 4096 |
| ASW1 | 32768 | 32768 | 32768 | 32768 |
| ASW2 | 32768 | 32768 | 32768 | 32768 |

## Root Bridge Assignment

| VLAN | Primary Root | Secondary Root |
|------|--------------|----------------|
| 10 | DSW1 | DSW2 |
| 20 | DSW2 | DSW1 |
| 30 | DSW1 | DSW2 |
| 99 | DSW2 | DSW1 |

This design allows different VLANs to use different
logical Spanning Tree topologies.

## Bridge IDs

| Switch | MAC Address |
|--------|-------------|
| DSW1 | 000C.85DC.4ED1 |
| DSW2 | 00D0.BAB0.A1E4 |
| ASW1 | 0060.5C8A.9B72 |
| ASW2 | 0001.431E.DE46 |

## Verified Root Bridge Elections

| VLAN | Root Bridge | Effective Priority |
|------|-------------|--------------------|
| 10 | DSW1 | 4106 |
| 20 | DSW2 | 4116 |
| 30 | DSW1 | 4126 |
| 99 | DSW2 | 4195 |

The effective bridge priority includes the Extended System ID.

```text
Effective Priority = Configured Priority + VLAN ID
```

For example:

```text
VLAN 10:

4096 + 10 = 4106
```

## Device Configuration

The following configurations represent a recommended,
reproducible baseline for this laboratory.

They were reconstructed from the intended network design
and supplied evidence rather than directly exported from
the running configurations.

### DSW1 Configuration

```cisco
enable
configure terminal

hostname DSW1

spanning-tree mode rapid-pvst

vlan 10
 name ADMIN
exit

vlan 20
 name IT
exit

vlan 30
 name USERS
exit

vlan 99
 name NATIVE
exit

vlan 998
 name PARKING
exit

spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 8192
spanning-tree vlan 30 priority 4096
spanning-tree vlan 99 priority 8192

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
 no shutdown
exit

interface fastEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
 no shutdown
exit

interface range fastEthernet 0/2 - 24
 switchport mode access
 switchport access vlan 998
 shutdown
exit

end
write memory
```

### DSW2 Configuration

```cisco
enable
configure terminal

hostname DSW2

spanning-tree mode rapid-pvst

vlan 10
 name ADMIN
exit

vlan 20
 name IT
exit

vlan 30
 name USERS
exit

vlan 99
 name NATIVE
exit

vlan 998
 name PARKING
exit

spanning-tree vlan 10 priority 8192
spanning-tree vlan 20 priority 4096
spanning-tree vlan 30 priority 8192
spanning-tree vlan 99 priority 4096

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
 no shutdown
exit

interface fastEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
 no shutdown
exit

interface range fastEthernet 0/2 - 24
 switchport mode access
 switchport access vlan 998
 shutdown
exit

end
write memory
```

### ASW1 Configuration

```cisco
enable
configure terminal

hostname ASW1

spanning-tree mode rapid-pvst

vlan 10
 name ADMIN
exit

vlan 20
 name IT
exit

vlan 30
 name USERS
exit

vlan 99
 name NATIVE
exit

vlan 998
 name PARKING
exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
 no shutdown
exit

interface fastEthernet 0/10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface fastEthernet 0/11
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface fastEthernet 0/12
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface range fastEthernet 0/1 - 9
 switchport mode access
 switchport access vlan 998
 shutdown
exit

interface range fastEthernet 0/13 - 24
 switchport mode access
 switchport access vlan 998
 shutdown
exit

end
write memory
```

### ASW2 Configuration

```cisco
enable
configure terminal

hostname ASW2

spanning-tree mode rapid-pvst

vlan 10
 name ADMIN
exit

vlan 20
 name IT
exit

vlan 30
 name USERS
exit

vlan 99
 name NATIVE
exit

vlan 998
 name PARKING
exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
 no shutdown
exit

interface fastEthernet 0/10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface fastEthernet 0/11
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface fastEthernet 0/12
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface range fastEthernet 0/1 - 9
 switchport mode access
 switchport access vlan 998
 shutdown
exit

interface range fastEthernet 0/13 - 24
 switchport mode access
 switchport access vlan 998
 shutdown
exit

end
write memory
```

## Rapid PVST+ Load Balancing

Rapid PVST+ maintains an independent Spanning Tree
instance for every VLAN.

By assigning different Root Bridges to different VLANs,
network administrators can distribute traffic across
redundant physical links.

### VLAN 10 and VLAN 30

```text
Root Bridge: DSW1

Expected host traffic path:

ASW1 --> DSW1 --> ASW2
```

### VLAN 20 and VLAN 99

```text
Root Bridge: DSW2

Expected VLAN 20 host traffic path:

ASW1 --> DSW2 --> ASW2
```

VLAN 99 is reserved for native VLAN operation and
does not contain end-user hosts.

This design distributes forwarding paths by VLAN.

Unlike EtherChannel, Rapid PVST+ does not aggregate
physical interfaces into a single logical link or
perform hash-based per-flow load balancing.

Actual host traffic paths require additional
verification using Packet Tracer Simulation mode.

## Root Path Cost Analysis

The reported Spanning Tree costs correspond to
the short path cost method.

| Interface Type | STP Cost |
|----------------|----------|
| FastEthernet | 19 |
| GigabitEthernet | 4 |

### Direct Path Between Distribution Switches

```text
DSW1 --> DSW2

Root Path Cost = 19
```

### Alternative Path Through an Access Switch

```text
DSW1 --> ASW2 --> DSW2

Root Path Cost = 4 + 4 = 8
```

Spanning Tree selects the path with the lowest
accumulated Root Path Cost.

Therefore, the non-root distribution switch can
prefer a path through an access switch instead of
the direct FastEthernet connection.

## Root Path Cost Results

| Switch | VLAN 10 | VLAN 20 | VLAN 30 | VLAN 99 |
|--------|---------|---------|---------|---------|
| DSW1 | 0 | 8 | 0 | 8 |
| DSW2 | 8 | 0 | 8 | 0 |
| ASW1 | 4 | 4 | 4 | 4 |
| ASW2 | 4 | 4 | 4 | 4 |

These accumulated costs match the values reported
in the supplied Spanning Tree outputs.

## Spanning Tree Tie-Breaking

When multiple paths have the same Root Path Cost,
Spanning Tree applies additional tie-breaking criteria.

The Root Port selection process considers:

1. Lowest Root Bridge ID.
2. Lowest accumulated Root Path Cost.
3. Lowest sender Bridge ID.
4. Lowest sender Port ID.
5. Lowest local Port ID, when required.

Both access switches provide paths with equal
accumulated costs.

```text
ASW1 MAC: 0060.5C8A.9B72

ASW2 MAC: 0001.431E.DE46
```

Because both access switches have equal priorities,
ASW2 has the lower Bridge ID.

Therefore, ASW2 should win the relevant equal-cost
Root Port selection tie.

Some observed CLI results did not match this
expected outcome and require additional investigation.

## Expected Converged Port Roles

The following table represents the theoretical
converged topology based on the documented cabling,
Bridge IDs, and interface costs.

| Switch | Interface | VLAN 10/30 | VLAN 20/99 |
|--------|-----------|------------|------------|
| DSW1 | Fa0/1 | DP | AP |
| DSW1 | Gi0/1 | DP | AP |
| DSW1 | Gi0/2 | DP | RP |
| DSW2 | Fa0/1 | AP | DP |
| DSW2 | Gi0/1 | AP | DP |
| DSW2 | Gi0/2 | RP | DP |
| ASW1 | Gi0/1 | RP | DP |
| ASW1 | Gi0/2 | DP | RP |
| ASW2 | Gi0/1 | RP | DP |
| ASW2 | Gi0/2 | DP | RP |

### Abbreviations

| Abbreviation | Meaning |
|--------------|---------|
| DP | Designated Port |
| RP | Root Port |
| AP | Alternate Port |
| FWD | Forwarding |
| BLK | Blocking/Discarding |

Root and Designated Ports normally forward traffic
in the converged topology.

Alternate Ports remain in the Discarding state
to prevent Layer 2 loops.

## Layer 2 Security

### Parking VLAN

VLAN 998 was introduced as a dedicated parking VLAN
for unused switch interfaces.

Unused interfaces are assigned to this VLAN and
administratively disabled.

```cisco
interface range fastEthernet 0/1 - 9
 switchport mode access
 switchport access vlan 998
 shutdown
```

The parking VLAN is not permitted on the trunks.

This reduces unnecessary exposure of unused
network interfaces.

The implementation was directly verified on ASW1.

### Dedicated Native VLAN

VLAN 99 is used as the native VLAN instead of
the default VLAN 1.

```cisco
switchport trunk native vlan 99
```

Both ends of every trunk must use the same
native VLAN configuration.

### Trunk VLAN Restrictions

Only the necessary VLANs are permitted across
the trunk interfaces.

```cisco
switchport trunk allowed vlan 10,20,30,99
```

### DTP Negotiation

Static trunk interfaces should disable unnecessary
Dynamic Trunking Protocol negotiation.

```cisco
switchport mode trunk
switchport nonegotiate
```

### PortFast and BPDU Guard

PortFast allows interfaces connected to end devices
to transition immediately to Forwarding.

BPDU Guard protects access interfaces against
unexpected BPDU reception.

```cisco
spanning-tree portfast
spanning-tree bpduguard enable
```

PortFast does not disable Spanning Tree.

The operational status of DTP, PortFast, and
BPDU Guard requires additional verification.

## Connectivity Verification

ICMP connectivity tests were performed between
hosts belonging to the same VLAN.

### VLAN 10 - ADMIN

```bash
ping 192.168.10.20
```

| Metric | Result |
|--------|--------|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |

### VLAN 20 - IT

```bash
ping 192.168.20.20
```

| Metric | Result |
|--------|--------|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |

### VLAN 30 - USERS

```bash
ping 192.168.30.20
```

| Metric | Result |
|--------|--------|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |

### Connectivity Summary

| VLAN | Source | Destination | Result |
|------|--------|-------------|--------|
| 10 | PC0 | PC3 | Successful |
| 20 | PC1 | PC4 | Successful |
| 30 | PC2 | PC5 | Successful |

All twelve ICMP requests shown in the supplied
evidence received successful replies.

Additional inter-VLAN isolation tests remain pending.

## Troubleshooting

### Incident 01 - Native VLAN Mismatch

During the initial configuration, the following
CDP warning was observed:

```text
%CDP-4-NATIVE_VLAN_MISMATCH
```

Spanning Tree also reported a PVID inconsistency:

```text
Root BKN* P2p *PVID_Inc
```

This indicates that the native VLAN configuration
was inconsistent between connected switch interfaces.

#### Recommended Correction

Configure the same native VLAN on both ends
of each trunk.

```cisco
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
```

Later ASW1 outputs no longer showed the PVID
inconsistency.

However, native VLAN consistency across every
trunk requires final verification.

### Incident 02 - Unexpected Alternate Port State

DSW1 reported the following interface role
for VLANs 10 and 30:

```text
Gi0/2    Altn FWD    4
```

An Alternate Port should normally remain in
Discarding after convergence.

Additionally, DSW1 was identified as the Root Bridge
for these VLANs.

This behavior is inconsistent with the expected
stable topology.

### Incident 03 - Multiple Root Ports

DSW2 reported:

```text
Fa0/1    Root BLK    19
Gi0/1    Root FWD    4
Gi0/2    Desg FWD    4
```

A non-root switch should have only one Root Port
per converged Spanning Tree instance.

The selected Root Port also differed from the
expected equal-cost tie-breaking result.

These inconsistencies require additional
investigation.

A Packet Tracer simulation issue is a possible
explanation, but the exact cause has not been
conclusively established.

### Incident 04 - Access VLAN Inconsistency

ASW2 reported Fa0/12 under VLAN 20 instead of
the intended VLAN 30.

The following commands should be used to verify
the interface configuration:

```cisco
show vlan brief
show interfaces fastEthernet 0/12 switchport
```

If necessary, the interface should be corrected:

```cisco
configure terminal

interface fastEthernet 0/12
 switchport mode access
 switchport access vlan 30
exit

end
```

The VLAN 30 connectivity test was successful,
but access-port membership should still be confirmed.

### Incident 05 - Interface Speed Inconsistency

ASW1 reported an operational speed of a-100
on its GigabitEthernet interfaces while Spanning
Tree reported an interface cost of 4.

The negotiated interface speed and configured
Spanning Tree path costs should be verified.

```cisco
show interfaces status
show interfaces gigabitEthernet 0/1
show interfaces gigabitEthernet 0/2
show spanning-tree detail
```

The path cost analysis in this report uses the
costs actually displayed by Spanning Tree.

## Verification Commands

### Spanning Tree

```cisco
show spanning-tree
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 99
show spanning-tree summary
show spanning-tree detail
```

### VLANs and Trunks

```cisco
show vlan brief
show interfaces trunk
show interfaces switchport
show interfaces status
```

### Device Configuration

```cisco
show running-config
show startup-config
show cdp neighbors
show mac address-table
```

### Save Configuration

```cisco
copy running-config startup-config
```

## Laboratory Results

- Four-switch redundant Layer 2 topology implemented.
- Six end devices configured.
- Multiple VLANs created and analyzed.
- Rapid PVST+ enabled.
- Intended Root Bridge elections verified.
- Independent Spanning Tree instances analyzed.
- Root Path Costs calculated and verified.
- VLAN-specific forwarding paths designed.
- Successful connectivity demonstrated across
  three user VLANs.
- Parking VLAN and disabled unused interfaces
  verified on ASW1.
- Native VLAN inconsistencies investigated.
- Unexpected Spanning Tree behavior documented.
- Additional verification requirements identified.

## Pending Validation

The following tests remain available for
future laboratory extensions:

- Verify native VLAN consistency on all trunks.
- Confirm ASW2 access-port membership.
- Verify PortFast and BPDU Guard operation.
- Verify DTP negotiation is disabled.
- Confirm all expected Spanning Tree port roles.
- Trace VLAN-specific paths using Simulation mode.
- Perform negative inter-VLAN connectivity tests.
- Simulate distribution switch failures.
- Simulate access-switch uplink failures.
- Manipulate interface-specific STP costs.
- Verify topology recovery after failures.

## Laboratory Limitations

Cisco Packet Tracer is a network simulation platform
and may not reproduce every behavior of physical
Cisco switching hardware.

Several observed port roles were inconsistent with
the theoretical converged Spanning Tree topology.

Successful connectivity does not independently
prove that every Spanning Tree instance is operating
as intended.

The expected topology and observed results are
documented separately to maintain technical accuracy.

No unperformed failover tests or convergence
measurements are claimed.

## Repository Structure

```text
12-Rapid-PVST-Load-Balancing/
|
|-- README.md
|-- 12-Rapid-PVST-Load-Balancing.pdf
|-- Rapid-PVST-Load-Balancing.pkt
|
|-- evidence/
    |-- Original Packet Tracer screenshots
```

## Technical Documentation

The complete technical report includes the original
Packet Tracer screenshots, network configurations,
Spanning Tree analysis, connectivity verification,
troubleshooting, and technical conclusions.

[View Full Laboratory Report (PDF)](./12-Rapid-PVST-Load-Balancing.pdf)

## Skills Demonstrated

- Enterprise Network Architecture
- Hierarchical Network Design
- Cisco IOS Configuration
- Layer 2 Switching
- Rapid Spanning Tree Protocol
- Rapid PVST+
- VLAN-Based Load Balancing
- Root Bridge Election
- Root Path Cost Analysis
- STP Tie-Breaking
- IEEE 802.1Q Trunking
- Native VLAN Configuration
- Network Segmentation
- Layer 2 Security
- Interface Hardening
- Network Troubleshooting
- Technical Documentation

## Key Takeaways

Rapid PVST+ provides independent Spanning Tree
instances for different VLANs.

Assigning different Root Bridges allows network
administrators to distribute forwarding paths
across redundant network infrastructure.

Spanning Tree selects paths based on accumulated
cost rather than physical distance or hop count.

Layer 2 security practices, such as dedicated
parking VLANs, restricted trunks, and disabled
unused interfaces, improve network security.

Successful ICMP connectivity is an important
verification step, but it must be complemented
by control-plane and interface-level analysis.

Understanding these mechanisms is essential
for designing, implementing, securing, and
troubleshooting enterprise networks.

## Author

**Saul V. | Systems Engineering Student**

Networking | Linux | Cybersecurity | Cisco CCNA

Part of the CCNA 200-301 Networking Labs portfolio.
