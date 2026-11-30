# Lab 01 – Basic LAN Configuration

## Objective
Configure a Cisco 2960-24TT-L switch and four workstations in Packet Tracer, verify local IPv4 connectivity, and examine ARP and MAC address learning.

## Topology
One switch (IOS hostname SW01), four PCs connected via FastEthernet0/1–4, all in VLAN 1. No router or default gateway is needed for local communication.

| Device | IPv4 address | Port |
|---|---|---|
| SW01 | 192.168.10.2/24 | VLAN 1 SVI |
| PC0 | 192.168.10.10/24 | Fa0/1 |
| PC1 | 192.168.10.11/24 | Fa0/2 |
| PC2 | 192.168.10.12/24 | Fa0/3 |
| PC3 | 192.168.10.13/24 | Fa0/4 |

## Configuration
Configured hostname, management SVI and access ports using Cisco IOS. The following is the intended lab configuration, not an exported running configuration.

```cisco
hostname SW01
interface vlan 1
 ip address 192.168.10.2 255.255.255.0
 no shutdown
interface range fa0/1 - 4
 switchport mode access
 switchport access vlan 1
 spanning-tree portfast
 no shutdown
```

## Verification
- `show interfaces status`: Fa0/1–4 connected at 100 Mbps, full duplex.
- `show vlan brief`: VLAN 1 active.
- `show mac address-table`: four dynamic entries learned on Fa0/1–4.
- PC0 ping to 192.168.10.13: 4/4 replies.
- PC0 ping to 192.168.10.2: initial 3/4 replies, repeat 4/4 replies. Initial timeout is consistent with ARP resolution.
- `arp -a`: dynamic entries for 192.168.10.2 and 192.168.10.11–13.

## Evidence
![Topology](topology.png)
![Ping and ARP verification](ping-arp.png)
![Switch MAC address table](switch-verification.png)

## Takeaway
ARP resolves local IPv4 addresses to MAC addresses, while the Layer 2 switch learns source MAC addresses and forwards Ethernet frames based on its MAC address table.

The Packet Tracer .pkt file and exported running configuration can be added separately.
