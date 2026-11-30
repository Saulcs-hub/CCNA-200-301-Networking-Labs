# Lab 10 - Rapid PVST+ and STP Troubleshooting

## Overview

This Cisco Packet Tracer lab implements Rapid Per-VLAN Spanning Tree
(Rapid PVST+) on three Cisco Catalyst 2960 switches in a redundant
Layer 2 network.

The laboratory focuses on VLAN-specific Root Bridge elections,
Spanning Tree port roles, network redundancy, connectivity verification,
and systematic troubleshooting.

## Objectives

- Implement Rapid PVST+.
- Configure VLANs and IEEE 802.1Q trunk links.
- Manipulate Spanning Tree bridge priorities.
- Identify Root, Designated, and Alternate Ports.
- Understand independent Spanning Tree instances per VLAN.
- Implement PortFast and BPDU Guard.
- Verify Layer 2 connectivity.
- Diagnose and troubleshoot unexpected STP behavior.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Cisco Catalyst 2960
- IEEE 802.1w (RSTP)
- IEEE 802.1Q
- Rapid PVST+
- VLANs and Trunking
- PortFast
- BPDU Guard
- ICMP

## Network Topology

```text
                    SW1
              Gi0/1    Gi0/2
                /        \
               /          \
          Gi0/1            Gi0/1
           SW2-------------SW3
             Gi0/2     Gi0/2
            |                |
          Fa0/10           Fa0/10
            |                |
           PC0              PC1
```

## Physical Connections

| Device A | Interface | Device B | Interface |
|----------|-----------|----------|-----------|
| SW1 | Gi0/1 | SW2 | Gi0/1 |
| SW1 | Gi0/2 | SW3 | Gi0/1 |
| SW2 | Gi0/2 | SW3 | Gi0/2 |
| SW2 | Fa0/10 | PC0 | Fa0 |
| SW3 | Fa0/10 | PC1 | Fa0 |

## IP Addressing Table

| Device | IP Address | Subnet Mask | VLAN |
|--------|------------|-------------|------|
| PC0 | 192.168.10.10 | 255.255.255.0 | 10 |
| PC1 | 192.168.10.20 | 255.255.255.0 | 10 |

A default gateway is not required because both hosts belong to
the same VLAN and IPv4 subnet.

## VLAN Configuration

| VLAN ID | Name | Purpose |
|---------|------|---------|
| 1 | DEFAULT | Default VLAN |
| 10 | USERS | End-user connectivity |

## Rapid PVST+ Configuration

Rapid PVST+ maintains an independent Spanning Tree instance
for each VLAN.

Each instance independently determines:

- Root Bridge
- Root Path Cost
- Root Ports
- Designated Ports
- Alternate Ports
- Port states

This allows the same physical interface to have different
Spanning Tree roles depending on the VLAN.

## Bridge Priority Configuration

### Initial Configuration

| Switch | VLAN 1 Priority | VLAN 10 Priority |
|--------|-----------------|------------------|
| SW1 | 32768 | 4096 |
| SW2 | 32768 | 8192 |
| SW3 | 32768 | 32768 |

### Bridge IDs

| Switch | MAC Address |
|--------|-------------|
| SW1 | 00D0.BC9E.2D60 |
| SW2 | 000A.F3AC.009D |
| SW3 | 0060.5C61.059A |

Initially, SW2 was elected Root Bridge for VLAN 1 because
it had the lowest MAC address among switches with equal
bridge priorities.

SW1 was configured as Root Bridge for VLAN 10 through
a lower bridge priority.

During troubleshooting, SW1 was also configured as
Root Bridge for VLAN 1.

## Device Configuration

The following configurations represent the reproducible
configuration intended for the final laboratory.

The initial implementation allowed only VLAN 10 on the
trunk links. During troubleshooting, VLANs 1 and 10 were
temporarily permitted.

PortFast and BPDU Guard are included as intended access-port
settings, although their final operational status was not
independently verified in the captured evidence.

### SW1 Configuration

```cisco
enable
configure terminal

hostname SW1

spanning-tree mode rapid-pvst

vlan 10
 name USERS
exit

spanning-tree vlan 1 priority 4096
spanning-tree vlan 10 priority 4096

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 1,10
 no shutdown
exit

end
write memory
```

### SW2 Configuration

```cisco
enable
configure terminal

hostname SW2

spanning-tree mode rapid-pvst

vlan 10
 name USERS
exit

spanning-tree vlan 10 priority 8192

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 1,10
 no shutdown
exit

interface fastEthernet 0/10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

end
write memory
```

### SW3 Configuration

```cisco
enable
configure terminal

hostname SW3

spanning-tree mode rapid-pvst

vlan 10
 name USERS
exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 1,10
 no shutdown
exit

interface fastEthernet 0/10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

end
write memory
```

## RSTP Port Roles

| Role | Description |
|------|-------------|
| Root Port | Best path toward the Root Bridge |
| Designated Port | Best port toward the root for a network segment |
| Alternate Port | Alternative path toward the Root Bridge |
| Backup Port | Backup for a Designated Port on the same shared segment |

## RSTP Port States

| State | Learns MAC Addresses | Forwards Frames |
|-------|---------------------|-----------------|
| Discarding | No | No |
| Learning | Yes | No |
| Forwarding | Yes | Yes |

## Expected Spanning Tree Topology

The expected converged topology for VLAN 10 is:

| Switch | Interface | Role | State |
|--------|-----------|------|-------|
| SW1 | Gi0/1 | Designated | Forwarding |
| SW1 | Gi0/2 | Designated | Forwarding |
| SW2 | Gi0/1 | Root | Forwarding |
| SW2 | Gi0/2 | Designated | Forwarding |
| SW3 | Gi0/1 | Root | Forwarding |
| SW3 | Gi0/2 | Alternate | Discarding |

### Root Path Cost

| Switch | Root Path Cost |
|--------|----------------|
| SW1 | 0 |
| SW2 | 4 |
| SW3 | 4 |

SW2 wins the Designated Port election on the segment
between SW2 and SW3 because both switches have the same
Root Path Cost, but SW2 has a lower Bridge ID.

## PortFast and BPDU Guard

PortFast allows access interfaces connected to end devices
to transition immediately to the Forwarding state.

BPDU Guard protects these interfaces against unexpected
BPDU reception.

If a protected interface receives a BPDU, it is normally
placed into an err-disabled state.

PortFast does not disable Spanning Tree.

## Troubleshooting

### Problem Description

During the implementation, an unexpected Spanning Tree
behavior was identified.

SW1 reported itself as the Root Bridge for VLAN 10,
but its GigabitEthernet 0/2 interface appeared as an
Alternate Port in the Blocking state.

```text
VLAN0010

Root ID
 Priority    4106
 Address     00D0.BC9E.2D60
 This bridge is the root

Interface    Role    Sts    Cost
Gi0/1        Desg    FWD    4
Gi0/2        Altn    BLK    4
```

This behavior was inconsistent with the expected converged
RSTP topology because the Root Bridge should have Designated
Ports on both active point-to-point switch links in this
specific network design.

Earlier CLI outputs also showed inconsistent Root Bridge
information across the switches.

### Diagnostic Process

The following steps were performed:

1. Verified Rapid PVST+ operation.
2. Examined Root Bridge elections.
3. Compared Bridge IDs and bridge priorities.
4. Verified VLAN membership.
5. Examined trunk configuration.
6. Temporarily allowed VLANs 1 and 10 on trunk interfaces.
7. Configured SW1 as Root Bridge for both VLANs.
8. Examined interface roles and states.
9. Restarted the affected physical interface.

### Resolution

The affected interface was administratively disabled
and subsequently re-enabled.

```cisco
configure terminal

interface gigabitEthernet 0/2
 shutdown
 no shutdown
exit

end
write memory
```

After restarting the interface, the topology visually
returned to its expected state.

The final Packet Tracer screenshot showed the link
between SW1 and SW3 active, while the redundant interface
on SW3 appeared blocked.

A residual simulator state is a possible explanation.
However, the exact root cause was not conclusively established.

The final per-VLAN port roles require additional CLI
verification.

## Verification Commands

```cisco
show spanning-tree
show spanning-tree vlan 1
show spanning-tree vlan 10
show spanning-tree summary
show spanning-tree detail
show interfaces trunk
show vlan brief
show running-config
```

## Connectivity Testing

Connectivity between the end devices was tested using ICMP.

```bash
ping 192.168.10.20
```

### Test Results

| Metric | Result |
|--------|--------|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packets lost | 0 |
| Packet loss | 0% |

Two successful ping tests were captured before the final
interface reset.

Post-resolution connectivity and convergence timing
were not measured in the supplied evidence.

## Laboratory Results

- Rapid PVST+ implemented on Cisco Catalyst 2960 switches.
- VLAN 10 created and access-port membership verified.
- IEEE 802.1Q trunking implemented.
- VLAN-specific Root Bridge elections analyzed.
- Spanning Tree port roles and states examined.
- Redundant Layer 2 topology established.
- Successful end-to-end connectivity demonstrated.
- Unexpected RSTP behavior identified and investigated.
- Affected interface restarted successfully.
- SW1 configuration saved to startup configuration.

## Technical Documentation

The complete laboratory documentation, including configuration,
topology analysis, troubleshooting procedures, and original
Packet Tracer screenshots, is available below.

[View Full Laboratory Report (PDF)](./10-Rapid-PVST-Troubleshooting.pdf)

## Skills Demonstrated

- Layer 2 Network Design
- Cisco IOS Configuration
- Rapid Spanning Tree Protocol
- Rapid PVST+
- VLAN Management
- IEEE 802.1Q Trunking
- Bridge Priority Manipulation
- Network Redundancy
- Port Security Fundamentals
- Network Troubleshooting
- Technical Documentation
- Network Verification

## Key Takeaways

This laboratory demonstrates the importance of understanding
Spanning Tree behavior beyond basic device configuration.

Analyzing Bridge IDs, Root Path Costs, port roles, and
independent VLAN instances makes it possible to predict
network behavior and identify inconsistencies.

Successful connectivity alone does not guarantee that
the network topology is operating as intended.

Systematic troubleshooting and verification are essential
skills for network engineers.

## Author

**Saul V. | Systems Engineering Student**

Networking | Linux | Cybersecurity | Cisco CCNA

Part of the CCNA 200-301 Networking Labs portfolio.
