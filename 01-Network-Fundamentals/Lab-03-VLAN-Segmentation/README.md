# Lab 03 – VLAN Segmentation

## Objective
Configure two departmental VLANs on a Cisco Catalyst 2960 switch, migrate the management SVI to VLAN 10, and verify intra-VLAN connectivity and inter-VLAN isolation using Cisco Packet Tracer.

## Topology and Addressing

The topology consists of one Cisco 2960 switch (SW01) and four workstations. No router or default gateway is configured.

| Device | Interface | VLAN | IPv4 Address |
|---|---|---|---|
| PC0 | Fa0/1 | 10 – IT | 192.168.10.10/24 |
| PC1 | Fa0/2 | 10 – IT | 192.168.10.11/24 |
| PC2 | Fa0/3 | 20 – FINANCE | 192.168.20.10/24 |
| PC3 | Fa0/4 | 20 – FINANCE | 192.168.20.11/24 |
| SW01 | VLAN 10 SVI | 10 – IT | 192.168.10.2/24 |

## Switch Configuration

The following commands reproduce the intended VLAN configuration, rather than a full exported running configuration.

```cisco
enable
configure terminal
vlan 10
 name IT
exit
vlan 20
 name FINANCE
exit
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
exit
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
exit
interface vlan 1
 no ip address
 shutdown
exit
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit
end
copy running-config startup-config
```

## Verification

| Source | Destination | Replies | Result |
|---|---|---|---|
| PC0 | PC1 (192.168.10.11) | 4/4 | Passed |
| PC0 | PC2 (192.168.20.10) | 0/4 | Expected isolation |
| PC0 | PC3 (192.168.20.11) | 0/4 | Expected isolation |
| PC0 | SW01 (192.168.10.2) | 3/4 | Reachable; initial timeout |
| PC2 | PC3 (192.168.20.11) | 4/4 | Passed after troubleshooting |
| PC2 | PC0 (192.168.10.10) | 0/4 | Expected isolation |
| PC2 | SW01 (192.168.10.2) | 0/4 | Expected isolation |

The initial management ping timeout is consistent with ARP resolution. Both VLANs are active, all four access ports are connected, VLAN 1's SVI is administratively down, and VLAN 10's SVI is up/up.

### MAC Address Table

| VLAN | MAC Address | Type | Port |
|---|---|---|---|
| 10 | 0030.f2a5.925c | Dynamic | Fa0/1 |
| 10 | 0060.2fbd.e42c | Dynamic | Fa0/2 |
| 20 | 0001.63b9.e3ed | Dynamic | Fa0/3 |
| 20 | 00e0.f983.858c | Dynamic | Fa0/4 |

### Troubleshooting

The initial PC2-to-PC3 ping failed. The access ports were already assigned to VLAN 20, so troubleshooting focused on endpoint addressing and MAC learning. A subsequent test returned four successful replies, and the switch learned both Finance MAC addresses. The exact corrective change was not documented.

## Screenshots

### VLAN and interface verification
![VLAN configuration](sw01-config1.png)

### Management SVI verification
![Management SVI](sw01-config2.png)

### IT connectivity and isolation
![PC0 ping tests](pc0-ping.png)

### Finance connectivity and isolation
![PC2 ping tests](pc2-ping.png)

### Final MAC address table
![MAC address table](sw01-addresstable.png)

## Key Takeaways

- VLANs create separate Layer 2 broadcast domains on shared physical infrastructure.
- Access ports associate endpoint traffic with a specific VLAN.
- Devices in separate IP subnets require Layer 3 routing to communicate.
- MAC address learning is VLAN-specific.
- A management SVI provides an IP endpoint for switch administration.

## Conclusion

Successfully demonstrated departmental VLAN segmentation, local connectivity within both VLANs, and isolation between the two networks in the absence of inter-VLAN routing. Save the running configuration and Packet Tracer project before committing the lab.
