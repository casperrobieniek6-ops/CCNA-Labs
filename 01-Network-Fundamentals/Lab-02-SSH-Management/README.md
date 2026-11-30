# Lab 02 – Cisco IOS & SSH Management

## Objective
Configure secure remote administration on a Cisco 2960 switch using SSHv2, local authentication, and a standard IPv4 access control list (ACL). Verify that authorized management access works while unauthorized SSH and Telnet sessions are rejected.

## Topology and addressing

The topology builds on Lab 01: one Cisco 2960 switch (SW01) and four workstations in VLAN 1, using the 192.168.10.0/24 subnet.

| Device | IPv4 address | Role | SSH policy |
|---|---|---|---|
| SW01 | 192.168.10.2 | Management SVI | SSH server |
| PC0 | 192.168.10.10 | Administrator | Permit |
| PC1 | 192.168.10.11 | Workstation | Deny |
| PC2 | 192.168.10.12 | Workstation | Deny |
| PC3 | 192.168.10.13 | Workstation | Deny |

## Configuration

The following commands summarize the lab configuration. The password placeholder must be replaced with a lab-only password.

```cisco
configure terminal
ip domain-name ccna.lab
username admin privilege 15 secret <LAB_PASSWORD>
crypto key generate rsa
! Select 2048 bits when prompted
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3
ip access-list standard SSH-MGMT
 permit host 192.168.10.10
 deny any
 exit
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
 access-class SSH-MGMT in
 exit
end
copy running-config startup-config
```

## Verification results

| Test | Observed result |
|---|---|
| RSA key generation | 2048-bit keys generated successfully |
| `show ip ssh` | SSH version 2.0 enabled; 60-second authentication timeout; 3 retries |
| PC0 SSH login | Successful; SW01# prompt displayed |
| PC1 SSH login | Connection refused by remote host |
| PC1 ICMP connectivity | Repeat ping received 4/4 replies, 0% packet loss |
| PC0 Telnet | Connection closed without an interactive login |
| `show access-lists` | 3 permit matches and 16 deny matches at capture time |
| Running configuration | SSH-only transport and inbound ACL applied to VTY lines 0–15 |
| Configuration persistence | Startup configuration saved successfully (`[OK]`) |

PC2 and PC3 are denied by the configured policy; individual connection tests for those hosts are not shown in the evidence.

## Screenshots

### SSH configuration
![SSH configuration](ssh-config.png)

### Successful remote login from PC0
![Successful SSH login](desktop-ssh.png)

### Authorized SSH and rejected Telnet
![PC0 access tests](ssh-allowed.png)

### Unauthorized SSH and successful ICMP from PC1
![PC1 access tests](ssh-pc1.png)

### ACL counters and running configuration
![ACL verification](sw01-config1.png)

### VTY configuration and saved startup configuration
![Saved configuration](sw01-config2.png)

## Key takeaways

- SSH provides encrypted remote administration instead of plaintext Telnet.
- A standard IPv4 ACL filters traffic by source IP address. Applied inbound to VTY lines, it restricts remote terminal access without blocking normal ICMP connectivity.
- Local authentication and an idle session timeout help control administrative access.
- Saving the running configuration preserves the settings across simulated device restarts.

## Security note

This is an isolated Packet Tracer training environment. Any credentials visible in screenshots or embedded in the simulation must be disposable lab-only credentials and must never be reused on real equipment.
