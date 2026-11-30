# Lab 04 – 802.1Q VLAN Trunking

## Overview
This lab expands the departmental network from Lab 03 across two Cisco 2960 switches using an IEEE 802.1Q trunk. The objective is to maintain connectivity within each VLAN across separate switches while preserving isolation between VLANs without inter-VLAN routing.

## Network Topology

```text
                 Gi0/1  802.1Q  Gi0/1
          SW01 ====================== SW02
          /  \                         /  \
        PC0  PC2                     PC1  PC3
        IT   Finance                 IT   Finance
```

## IP Addressing

| Device | Switch | Interface | VLAN | IPv4 Address |
|---|---|---|---|---|
| PC0 | SW01 | Fa0/1 | 10 | 192.168.10.10/24 |
| PC1 | SW02 | Fa0/1 | 10 | 192.168.10.11/24 |
| PC2 | SW01 | Fa0/3 | 20 | 192.168.20.10/24 |
| PC3 | SW02 | Fa0/2 | 20 | 192.168.20.11/24 |
| SW01 | — | VLAN 10 SVI | 10 | 192.168.10.2/24 |
| SW02 | — | VLAN 10 SVI | 10 | 192.168.10.3/24 |

Endpoint assignments reflect the lab plan and observed active ports, including Fa0/3 on SW01. No default gateways or inter-VLAN routing are configured.

## VLAN Configuration

| VLAN | Name | Network |
|---|---|---|
| 10 | IT | 192.168.10.0/24 |
| 20 | FINANCE | 192.168.20.0/24 |
| 1 | Default / native | Not permitted for ordinary user traffic on the trunk |

## Cisco IOS Configuration

The following commands summarize the relevant configuration rather than reproducing a full exported running configuration.

### Both switches

```cisco
configure terminal
vlan 10
 name IT
exit
vlan 20
 name FINANCE
exit
interface gigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
exit
```

### SW01

```cisco
hostname SW01
interface fastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit
interface fastEthernet0/3
 switchport mode access
 switchport access vlan 20
exit
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit
end
```

### SW02

```cisco
hostname SW02
interface fastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit
interface fastEthernet0/2
 switchport mode access
 switchport access vlan 20
exit
interface vlan 10
 ip address 192.168.10.3 255.255.255.0
 no shutdown
exit
end
```

## Verification

```cisco
show interfaces trunk
show vlan brief
show interfaces gi0/1 switchport
show cdp neighbors
show ip interface brief
```

Both switches reported operational 802.1Q trunking on Gi0/1, native VLAN 1, and allowed and active VLANs 10 and 20. CDP confirmed the neighboring switches on Gi0/1. Both VLAN 10 management SVIs were up/up. Initial trunk output showed no VLANs in the spanning-tree forwarding state; a subsequent verification confirmed both VLANs forwarding on both switches.

![Initial trunk status](SW-Interfaces-Trunk.png)
![VLAN assignments](SW-Vlan-Brief.png)
![Trunk switchport configuration](SW-interfaces-gi01.png)
![CDP neighbor discovery](SW-CDP-Neighbors.png)
![Interface verification](SW-Brief1.png)
![Management SVI verification](SW-Brief2.png)

## Connectivity Testing

| Source | Destination | Observed result |
|---|---|---|
| PC0 | PC1 | 4/4 replies |
| PC2 | PC3 | 4/4 replies |
| PC0 | SW02 | 3/4 replies; initial timeout |
| PC0 | PC2 | 0/4 replies; expected |
| PC0 | PC3 | 0/4 replies; expected |
| PC2 | PC0 | Four timeouts; expected |

The initial management ping timeout is consistent with ARP resolution, although the exact cause was not independently verified.

![Baseline connectivity tests](PC-Pings.png)

## Troubleshooting Exercise

To simulate a trunk configuration fault, VLAN 20 was intentionally removed from the allowed VLAN list on SW02.

```cisco
configure terminal
interface gigabitEthernet0/1
 switchport trunk allowed vlan remove 20
end
```

VLAN 10 retained cross-switch connectivity (4/4 replies), while VLAN 20 lost cross-switch connectivity (0/4 replies). This demonstrated that an operational trunk does not guarantee every VLAN is permitted to traverse it.

![VLAN 20 disruption](VLAN20Test.png)

VLAN 20 was restored using:

```cisco
configure terminal
interface gigabitEthernet0/1
 switchport trunk allowed vlan add 20
end
```

| Phase | IT (PC0 to PC1) | Finance (PC2 to PC3) |
|---|---|---|
| Baseline | 4/4 | 4/4 |
| VLAN 20 removed | 4/4 | 0/4 |
| VLAN 20 restored | 1/4 | 4/4 |

Finance connectivity recovered fully. The IT retest showed temporary packet loss; STP reconvergence is a possible explanation, but not confirmed. A final IT retest with zero packet loss is recommended before closing the exercise.

![VLAN 20 restoration](VLAN20Restored.png)

## Configuration Persistence

On both switches, save the final configuration and verify the trunk again:

```cisco
show interfaces trunk
copy running-config startup-config
```

Save the Packet Tracer project as `Lab-04-802.1Q-Trunking.pkt`. Final configuration persistence was not shown in the supplied screenshots.

## Key Takeaways

- 802.1Q trunks carry traffic from multiple VLANs over a single physical link.
- VLAN tags preserve logical separation across switches.
- Native VLAN settings and allowed VLAN lists should be consistent across trunk endpoints.
- CDP helps identify directly connected Cisco devices and interfaces.
- STP forwarding state should be verified before diagnosing connectivity failures.
- An incorrect allowed VLAN list can cause a departmental outage while other VLANs remain operational.

## Environment
Cisco Packet Tracer | Cisco Catalyst 2960 | IEEE 802.1Q | IPv4 | VLANs | CDP | STP | ICMP
