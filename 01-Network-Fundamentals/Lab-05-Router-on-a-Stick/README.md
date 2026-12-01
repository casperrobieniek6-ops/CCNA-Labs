# Lab 05 - Router-on-a-Stick

## Objective
Implement inter-VLAN routing using a Cisco 2911 router and two Cisco 2960 switches in Cisco Packet Tracer. Verify 802.1Q subinterfaces, default gateways, directly connected routes, and recovery from a simulated Layer 3 outage.

## Network Topology

![Network topology](Topology.png)

R01 connects to SW01 through an 802.1Q trunk. SW01 and SW02 share a second trunk carrying VLANs 10 and 20. Each switch serves one IT workstation and one Finance workstation.

## IP Addressing

| Device | Interface / VLAN | IPv4 address | Default gateway |
|---|---|---|---|
| R01 | Gi0/0.10 | 192.168.10.1/24 | N/A |
| R01 | Gi0/0.20 | 192.168.20.1/24 | N/A |
| SW01 | VLAN 10 SVI | 192.168.10.2/24 | 192.168.10.1 |
| SW02 | VLAN 10 SVI | 192.168.10.3/24 | 192.168.10.1 |
| PC0 | VLAN 10 - IT | 192.168.10.10/24 | 192.168.10.1 |
| PC1 | VLAN 10 - IT | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | VLAN 20 - Finance | 192.168.20.10/24 | 192.168.20.1 |
| PC3 | VLAN 20 - Finance | 192.168.20.11/24 | 192.168.20.1 |

## Configuration

The following commands reproduce the lab design, rather than representing a complete exported running configuration. Existing VLANs and the inter-switch trunk are retained from Lab 04.

### SW01

```cisco
configure terminal
interface gigabitEthernet0/2
 description TRUNK-TO-R01
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport nonegotiate
 no shutdown
exit
ip default-gateway 192.168.10.1
end
```

### SW02

```cisco
configure terminal
ip default-gateway 192.168.10.1
end
```

### R01

```cisco
configure terminal
hostname R01
no ip domain-lookup
interface gigabitEthernet0/0
 description TRUNK-TO-SW01
 no shutdown
exit
interface gigabitEthernet0/0.10
 description IT-GATEWAY
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit
interface gigabitEthernet0/0.20
 description FINANCE-GATEWAY
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
end
```

## Router Verification

```cisco
show ip interface brief
show ip route
show interfaces gigabitEthernet0/0.10
show interfaces gigabitEthernet0/0.20
```

Both subinterfaces were up/up with the correct VLAN encapsulation. The routing table contained the following entries:

| Code | Network | Interface |
|---|---|---|
| C | 192.168.10.0/24 | Gi0/0.10 |
| L | 192.168.10.1/32 | Gi0/0.10 |
| C | 192.168.20.0/24 | Gi0/0.20 |
| L | 192.168.20.1/32 | Gi0/0.20 |

![Router interfaces and routing table](Router01Interfaces.png)

## Initial Connectivity Testing

| Source | Destination | ICMP replies |
|---|---|---|
| PC0 | PC1 | 4/4 |
| PC0 | Finance gateway | 4/4 |
| PC0 | PC2 | 4/4 |
| PC0 | PC3 | 3/4 |
| PC2 | Finance gateway | 4/4 |
| PC2 | PC0 | 4/4 |
| PC2 | PC1 | 3/4 |
| PC2 | SW01 | 2/4 |
| PC2 | SW02 | 2/4 |

All listed destinations responded. Initial timeouts are consistent with address resolution, although the exact cause was not independently verified.

![PC0 initial testing and traceroute](PC0InitialTest.png)

![PC2 initial testing](PC2InitialTest.png)

### Traceroute

PC0 successfully traced the path to PC3 (192.168.20.11):

```text
1  192.168.10.1
2  192.168.20.11
Trace complete.
```

Same-VLAN PC replies had TTL 128, while routed PC replies had TTL 127, consistent with traversal of one router.

## Troubleshooting: Layer 3 Outage

To simulate a Finance gateway failure, the VLAN 20 router subinterface was administratively disabled.

```cisco
configure terminal
interface gigabitEthernet0/0.20
 shutdown
end
show ip route
```

The connected Finance network and local gateway route disappeared from the routing table. PC0 received destination host unreachable messages from 192.168.10.1 when attempting to reach PC2. Same-VLAN connectivity remained operational across both switches.

![Layer 3 shutdown and connectivity testing](Layer03ShutdownTroubleshoot.png)

### Recovery

```cisco
configure terminal
interface gigabitEthernet0/0.20
 no shutdown
end
show ip route
```

The Finance routes returned to the routing table, and inter-VLAN connectivity was restored.

| Test | During outage | After restoration |
|---|---|---|
| PC0 to PC1 | 4/4 | 4/4 |
| PC2 to PC3 | 4/4 | 4/4 |
| PC0 to PC2 | 0/4 | 3/4 |
| PC2 to Finance gateway | No replies | 4/4 |

One initial timeout was observed on the restored PC0-to-PC2 connection. A repeat test is recommended to verify stable zero-loss connectivity.

![Layer 3 restoration and routing table](Layer03Restored.png)

## Key Takeaways

- Router-on-a-Stick uses a single physical router interface and multiple tagged logical subinterfaces to route between VLANs.
- Endpoints use their respective router subinterface as their default gateway.
- Directly connected routes are installed when the corresponding interfaces are operational.
- A Layer 3 gateway failure does not necessarily interrupt Layer 2 communication within a VLAN.
- ICMP, traceroute, interface status, and routing tables can be used together to isolate network faults.

## Finalization

Save the running configuration on R01, SW01 and SW02 using `copy running-config startup-config`, then save the Packet Tracer file. The supplied screenshots do not independently verify startup configuration persistence.

---
Part of the CCNA-Labs networking portfolio.
