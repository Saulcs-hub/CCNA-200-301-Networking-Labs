# Lab 11 - RSTP Convergence and Network Redundancy

## Overview

This lab extends Lab 10 by testing Rapid PVST+ failover in a redundant
Layer 2 topology using three Cisco Catalyst 2960 switches and two hosts.

The experiment examines alternate-path activation, Root Bridge
replacement, network convergence, and restoration of the original
Spanning Tree topology.

## Objectives

- Verify the initial Root Bridge and port roles.
- Simulate the failure of a Root Port.
- Observe the Alternate-to-Root Port transition.
- Analyze Root Path Cost changes.
- Verify network redundancy and ICMP connectivity.
- Simulate the isolation of the original Root Bridge.
- Verify the election of a new Root Bridge.
- Restore the original network topology.
- Develop network troubleshooting skills.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Cisco Catalyst 2960
- Rapid Spanning Tree Protocol (RSTP)
- Rapid PVST+
- IEEE 802.1w
- IEEE 802.1Q
- VLANs and Trunking
- BPDU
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

Both hosts belong to VLAN 10 (USERS).

A default gateway is not required because communication occurs
within the same VLAN and IPv4 subnet.

## VLAN Configuration

| VLAN ID | Name | Purpose |
|---------|------|---------|
| 1 | DEFAULT | Default VLAN |
| 10 | USERS | End-user connectivity |

## Bridge Priority Configuration

| Switch | MAC Address | Configured Priority | Effective Priority |
|--------|-------------|---------------------|--------------------|
| SW1 | 00D0.BC9E.2D60 | 4096 | 4106 |
| SW2 | 000A.F3AC.009D | 8192 | 8202 |
| SW3 | 0060.5C61.059A | 32768 | 32778 |

SW1 is the preferred Root Bridge for VLAN 10.

SW2 acts as the secondary Root Bridge because it has
the second-lowest Bridge ID.

The effective priority includes the Extended System ID:

```text
Effective Priority = Configured Priority + VLAN ID
```

## Device Configuration

The following configurations reconstruct the intended baseline
from Lab 10 and are not direct running-config exports.

VLANs 1 and 10 are permitted on trunk interfaces for the
diagnostic baseline.

PortFast and BPDU Guard are included as intended access-port
settings, although their operational status was not independently
verified during this laboratory.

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

spanning-tree vlan 10 priority 32768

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

---

## Phase 1 - Initial Spanning Tree Verification

Before introducing any network failure, the initial
Spanning Tree topology was verified on all three switches.

### Verification Command

```cisco
show spanning-tree vlan 10
```

### Initial Port Roles

| Switch | Interface | Role | State |
|--------|-----------|------|-------|
| SW1 | Gi0/1 | Designated | Forwarding |
| SW1 | Gi0/2 | Designated | Forwarding |
| SW2 | Gi0/1 | Root | Forwarding |
| SW2 | Gi0/2 | Designated | Forwarding |
| SW3 | Gi0/1 | Root | Forwarding |
| SW3 | Gi0/2 | Alternate | Discarding |

### Initial Root Path Costs

| Switch | Root Path Cost |
|--------|----------------|
| SW1 | 0 |
| SW2 | 4 |
| SW3 | 4 |

All three switches successfully identified SW1 as the
Root Bridge for VLAN 10.

SW2 won the Designated Port election on the segment
between SW2 and SW3 because both switches had equal
Root Path Costs, but SW2 had a lower Bridge ID.

### Initial Traffic Flow

```text
PC0 --> SW2 --> SW1 --> SW3 --> PC1
```

SW3 GigabitEthernet 0/2 remained in the Alternate
and Discarding state to prevent a Layer 2 loop.

### Evidence

![Initial RSTP Topology](./evidence/01-baseline.png)

---

## Phase 2 - Root Port Failure

### Failure Scenario

The primary connection between SW3 and SW1 was
administratively disabled to simulate a physical link failure.

### SW3 Configuration

```cisco
enable
configure terminal

interface gigabitEthernet 0/1
 shutdown
exit

end
```

### Expected RSTP Behavior

After losing its Root Port, SW3 should select its
existing Alternate Port as the new Root Port.

This allows the switch to maintain connectivity
without requiring a new Root Bridge election.

### Initial Test

During the first attempt, ICMP requests timed out
after the primary link was disabled.

Connectivity was observed again after restoring
the original interface.

Additional troubleshooting was performed to verify
whether the alternate path could operate independently.

### Evidence

![Root Port Failure](./evidence/02-link-failure.png)

![Initial Recovery](./evidence/03-initial-recovery.png)

### Successful Failover Test

The experiment was repeated while keeping
GigabitEthernet 0/1 administratively disabled.

The following result was obtained:

```text
VLAN0010

Root ID
 Priority    4106
 Address     00D0.BC9E.2D60
 Cost        8
 Port        26 (GigabitEthernet0/2)

Interface    Role    Sts    Cost
Gi0/2        Root    FWD    4
Fa0/10       Desg    FWD    19
```

This confirmed that GigabitEthernet 0/2 successfully
transitioned from Alternate to Root Port.

### Topology Changes

| Parameter | Before Failure | After Failure |
|-----------|----------------|---------------|
| Root Bridge | SW1 | SW1 |
| SW3 Root Port | Gi0/1 | Gi0/2 |
| Gi0/2 Role | Alternate | Root |
| Gi0/2 State | Discarding | Forwarding |
| SW3 Root Path Cost | 4 | 8 |
| Connectivity | Available | Recovered |

### Root Path Cost Calculation

```text
SW3 --> SW2 --> SW1

SW3 to SW2 = 4
SW2 to SW1 = 4

Total Root Path Cost = 8
```

The individual interface cost remains 4.

The accumulated Root Path Cost increases to 8 because
SW3 must now traverse two GigabitEthernet links to
reach the Root Bridge.

### New Traffic Flow

```text
PC0 --> SW2 --> SW3 --> PC1
```

This demonstrates that user traffic does not necessarily
need to traverse the Root Bridge.

### Connectivity Verification

```bash
ping 192.168.10.20
```

| Metric | Result |
|--------|--------|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |

Connectivity was successfully verified while the
primary link remained disabled.

### Evidence

![Successful Alternate Path Activation](./evidence/04-alternate-path.png)

---

## Phase 3 - Primary Link Restoration

The original Root Port was restored on SW3.

```cisco
configure terminal

interface gigabitEthernet 0/1
 no shutdown
exit

end
```

RSTP is expected to recalculate the available paths
toward the Root Bridge.

Because the direct connection provides a lower
Root Path Cost, it should be selected again.

| Available Path | Root Path Cost |
|----------------|----------------|
| SW3 --> SW1 | 4 |
| SW3 --> SW2 --> SW1 | 8 |

The original logical topology is expected to be
restored after convergence.

---

## Phase 4 - Root Bridge Isolation

### Failure Scenario

A more significant network failure was simulated
by administratively disabling both uplinks on SW1.

This isolated the original Root Bridge from
the remaining connected network.

### SW1 Configuration

```cisco
enable
configure terminal

interface range gigabitEthernet 0/1 - 2
 shutdown
exit

end
```

### Root Bridge Election

After SW1 became unreachable, the remaining switches
participated in a new Root Bridge election.

| Switch | Effective Priority | Status |
|--------|--------------------|--------|
| SW1 | 4106 | Isolated |
| SW2 | 8202 | New Root Bridge |
| SW3 | 32778 | Non-Root Bridge |

SW2 became the new Root Bridge because it had
the lowest Bridge ID among the remaining connected switches.

### SW2 Verification

```cisco
show spanning-tree vlan 10
```

Observed output:

```text
VLAN0010

Root ID
 Priority    8202
 Address     000A.F3AC.009D
 This bridge is the root

Interface    Role    Sts    Cost
Gi0/2        Desg    FWD    4
Fa0/10       Desg    FWD    19
```

### Expected Converged Port Roles

| Switch | Interface | Role | State |
|--------|-----------|------|-------|
| SW2 | Gi0/2 | Designated | Forwarding |
| SW3 | Gi0/2 | Root | Forwarding |
| SW2 | Fa0/10 | Designated | Forwarding |
| SW3 | Fa0/10 | Designated | Forwarding |

SW2 port roles were verified through CLI output.

SW3 port roles and its Root Path Cost of 4 are
the expected theoretical results for this scenario.

### Expected Root Path Costs

| Switch | Root Path Cost |
|--------|----------------|
| SW2 | 0 |
| SW3 | 4 |

### Connectivity Results

| Test Phase | Sent | Received | Lost |
|------------|------|----------|------|
| Before Failure | 4 | 4 | 0 |
| During Interruption | 4 | 0 | 4 |
| After Recovery | 4 | 4 | 0 |

The network successfully recovered connectivity
while the original Root Bridge remained isolated.

### Active Traffic Flow

```text
PC0 --> SW2 --> SW3 --> PC1
```

### Evidence

![Root Bridge Isolation and New Election](./evidence/05-root-isolation.png)

---

## Phase 5 - Original Root Bridge Restoration

The original Root Bridge was reconnected to the network.

### SW1 Configuration

```cisco
enable
configure terminal

interface range gigabitEthernet 0/1 - 2
 no shutdown
exit

end
```

### Verification

```cisco
show spanning-tree vlan 10
```

Observed output:

```text
VLAN0010

Root ID
 Priority    4106
 Address     00D0.BC9E.2D60
 This bridge is the root

Interface    Role    Sts    Cost
Gi0/1        Desg    FWD    4
Gi0/2        Desg    FWD    4
```

SW1 successfully recovered its position as Root Bridge
because its Bridge ID was lower than that of SW2.

RSTP does not permanently assign the Root Bridge role
to a particular switch.

Whenever superior BPDUs are received, the protocol
can recalculate the logical topology and select
a new Root Bridge.

### Expected Restored Topology

| Switch | Gi0/1 | Gi0/2 | Root Path Cost |
|--------|-------|-------|----------------|
| SW1 | Desg FWD | Desg FWD | 0 |
| SW2 | Root FWD | Desg FWD | 4 |
| SW3 | Root FWD | Altn BLK | 4 |

SW1's Root Bridge status and both Designated Ports
were verified through CLI output.

The final topology visually showed SW3 Gi0/2
returning to a blocked state.

Final CLI outputs from SW2 and SW3 and a
post-restoration ping were not captured.

### Evidence

![Original Root Bridge Restoration](./evidence/06-root-restoration.png)

---

## RSTP Convergence Summary

| Scenario | Root Bridge | SW3 Root Port | SW3 Root Path Cost |
|----------|-------------|---------------|--------------------|
| Initial Topology | SW1 | Gi0/1 | 4 |
| Primary Link Failure | SW1 | Gi0/2 | 8 |
| Root Bridge Isolation | SW2 | Gi0/2 | 4 (Expected) |
| Root Bridge Restoration | SW1 | Gi0/1 | 4 (Expected) |

## Alternate Port Behavior

An Alternate Port provides an additional path toward
the Root Bridge while preventing Layer 2 loops.

Although an Alternate Port remains in the Discarding
state, it can still receive and process BPDUs.

This allows RSTP to maintain information about
alternative paths before a network failure occurs.

When the active Root Port fails, the Alternate Port
can transition rapidly into the Root Port role.

```text
Alternate Port
      |
      v
Root Port Selection
      |
      v
Forwarding State
      |
      v
Connectivity Recovery
```

## Root Port Failure vs. Root Bridge Failure

| Feature | Root Port Failure | Root Bridge Failure |
|---------|-------------------|---------------------|
| Root Bridge Changes | Not necessarily | Yes, in the remaining network |
| Port Roles Recalculated | Yes | Yes |
| Alternative Path Selected | Yes, if available | Yes, if available |
| Temporary Packet Loss | Possible | Possible |
| Manual Reconfiguration Required | No | No |

## Control Plane and Data Plane

### Control Plane

The control plane is responsible for:

- BPDU exchange.
- Root Bridge election.
- Root Path Cost calculation.
- Port role selection.
- Spanning Tree topology recalculation.

### Data Plane

The data plane is responsible for:

- Ethernet frame forwarding.
- MAC address learning.
- VLAN traffic transport.
- End-to-end host connectivity.

ICMP was used to verify data-plane connectivity.

ICMP traffic does not initiate RSTP convergence.
RSTP operates independently through BPDU exchange
and link-state changes.

## Troubleshooting

During the initial failover test, connectivity
was temporarily lost and automatic recovery
was not immediately observed.

A second experiment was performed while keeping
the primary interface administratively disabled.

The following parameters were verified:

- Root Bridge ID.
- Root Port selection.
- Alternate Port transition.
- Root Path Cost.
- Interface forwarding state.
- End-to-end connectivity.

The successful second experiment confirmed that
the redundant path was operational.

The exact cause of the initial delayed recovery
was not conclusively established.

## Continuous Ping Results

An earlier continuous ping session recorded
the following statistics:

| Metric | Result |
|--------|--------|
| Packets Sent | 68 |
| Packets Received | 53 |
| Packets Lost | 15 |

These statistics include previous testing activity
and do not represent a controlled measurement
of RSTP convergence time.

## Verification Commands

```cisco
show spanning-tree
show spanning-tree vlan 10
show spanning-tree detail
show spanning-tree summary
show interfaces trunk
show vlan brief
show interfaces gigabitEthernet 0/2
show running-config
```

### Connectivity Commands

```bash
ping 192.168.10.20
ping -t 192.168.10.20
```

## Laboratory Results

- Rapid PVST+ baseline successfully verified.
- Root Bridge election successfully analyzed.
- Initial Spanning Tree port roles identified.
- Primary Root Port failure simulated.
- Alternate-to-Root Port transition verified.
- Root Path Cost increase from 4 to 8 verified.
- Network connectivity recovered through a redundant path.
- Original Root Bridge isolation simulated.
- SW2 successfully elected as the replacement Root Bridge.
- Original Root Bridge successfully restored.
- Network troubleshooting procedures documented.

## Laboratory Limitations

- Exact convergence times were not measured.
- No controlled PVST+ versus Rapid PVST+ timing
  comparison was performed.
- Packet Tracer behavior may differ from physical
  Cisco switching platforms.
- Some final port roles were inferred from the
  expected RSTP behavior rather than independently
  verified through CLI output.

## Evidence Files

| File | Description |
|------|-------------|
| 01-baseline.png | Initial RSTP topology and port roles |
| 02-link-failure.png | Primary Root Port failure |
| 03-initial-recovery.png | Initial connectivity recovery |
| 04-alternate-path.png | Successful alternate path activation |
| 05-root-isolation.png | Root Bridge isolation and new election |
| 06-root-restoration.png | Original Root Bridge restoration |

## Repository Structure

```text
11-RSTP-Convergence-Network-Redundancy/
|
|-- README.md
|-- 11-RSTP-Convergence-Network-Redundancy.pdf
|-- RSTP-Convergence-Lab.pkt
|
|-- evidence/
    |-- 01-baseline.png
    |-- 02-link-failure.png
    |-- 03-initial-recovery.png
    |-- 04-alternate-path.png
    |-- 05-root-isolation.png
    |-- 06-root-restoration.png
```

## Technical Documentation

The complete technical report includes configuration,
network topology analysis, original screenshots,
failover experiments, troubleshooting procedures,
and laboratory results.

[View Full Laboratory Report (PDF)](./11-RSTP-Convergence-Network-Redundancy.pdf)

## Skills Demonstrated

- Enterprise Network Design
- Cisco IOS Configuration
- Layer 2 Switching
- Rapid Spanning Tree Protocol
- Rapid PVST+
- Network Redundancy
- Root Bridge Election
- Root Path Cost Analysis
- BPDU Processing Concepts
- Network Failover Testing
- Control Plane and Data Plane Analysis
- Network Troubleshooting
- Technical Documentation

## Key Takeaways

RSTP provides network redundancy while preventing
Layer 2 switching loops.

The protocol can dynamically modify port roles
when physical links become unavailable.

The failure of a Root Port does not necessarily
require a new Root Bridge election.

When the original Root Bridge becomes unreachable,
the remaining switches elect a replacement according
to their Bridge IDs.

When the original Root Bridge becomes available again,
superior BPDUs can restore the original logical topology.

Understanding these mechanisms is essential for
designing, implementing, and troubleshooting
resilient enterprise networks.

## Author

**Saul V. | Systems Engineering Student**

Networking | Linux | Cybersecurity | Cisco CCNA

Part of the CCNA 200-301 Networking Labs portfolio.
