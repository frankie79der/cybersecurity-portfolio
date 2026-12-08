# LAB 007 — Small Business Network Infrastructure

**VLAN Segmentation | 802.1Q Trunking | Router-on-a-Stick | Inter-VLAN Routing | Internal Web Server**

**Platform:** Cisco Packet Tracer  
**Devices:** Cisco 2911 router, Cisco 2960 switch, two PC-PT workstations, and one Server-PT

## Project Overview

This project builds a small office network using **one physical switch**, **one router**, **two employee workstations**, and **one internal web server**.

The network is logically separated into an OFFICE VLAN and a SERVER VLAN. A single 802.1Q trunk connects the switch to the router, which uses **Router-on-a-Stick** subinterfaces to route traffic between the two IPv4 subnets.

The final tests demonstrate that an office computer can reach its default gateway, communicate with the server across VLANs, and load the internal HTTP website. Both office workstations successfully accessed the server through their browsers.

![Small business network topology](screenshots/x-001.webp)

## Objectives

- Build a simple, functional small-business network in Cisco Packet Tracer.
- Create and configure VLAN 10 (`OFFICE`) and VLAN 20 (`SERVER`).
- Assign access ports to the appropriate VLANs.
- Establish an 802.1Q trunk between the switch and router.
- Configure Router-on-a-Stick using two router subinterfaces.
- Configure static IPv4 addresses and default gateways.
- Verify intra-network gateway reachability and inter-VLAN communication.
- Host an internal HTTP site and access it from both office PCs.

## Network Addressing and Connections

| Device | Interface / Switch Port | VLAN | IPv4 address | Default gateway |
|---|---|---|---|---|
| PC0 | FastEthernet0 → Switch Fa0/1 | 10 — OFFICE | `192.168.10.10/24` | `192.168.10.1` |
| PC1 | FastEthernet0 → Switch Fa0/2 | 10 — OFFICE | `192.168.10.11/24` | `192.168.10.1` |
| Server0 | FastEthernet0 → Switch Fa0/3 | 20 — SERVER | `192.168.20.10/24` | `192.168.20.1` |
| Router0 | Gi0/0.10 (802.1Q VLAN 10) | 10 — OFFICE | `192.168.10.1/24` | — |
| Router0 | Gi0/0.20 (802.1Q VLAN 20) | 20 — SERVER | `192.168.20.1/24` | — |
| Switch0 ↔ Router0 | Switch Gi0/1 ↔ Router Gi0/0 | 802.1Q trunk | — | — |

**Office subnet:** `192.168.10.0/24`  
**Server subnet:** `192.168.20.0/24`  
**Allowed VLANs on trunk:** `10,20`  
**Server application:** HTTP on TCP port `80`

The device addresses are **lab-only private IPv4 addresses**. No Internet connection, DHCP service, or DNS resolution was configured.

## Implementation

### 1. Create VLANs on Switch0

```cisco
enable
configure terminal
vlan 10
 name OFFICE
 exit
vlan 20
 name SERVER
 exit
end
show vlan brief
```

Both VLANs appeared as `active`. Immediately after creation, access ports were still in the default VLAN 1.

[Evidence — VLAN creation and initial state](screenshots/001-switch-config.webp)

### 2. Assign switch access ports

```cisco
configure terminal
interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10
 exit
interface fastEthernet 0/3
 switchport mode access
 switchport access vlan 20
 exit
end
show vlan brief
```

The final port membership was:

```text
VLAN 10  OFFICE   Fa0/1, Fa0/2
VLAN 20  SERVER   Fa0/3
```

**Evidence:** [OFFICE port assignment](screenshots/002-switch-vlan10-config.webp) · [SERVER port assignment](screenshots/003-switch-vlan20-config.webp)

### 3. Enable the router interface and configure the trunk

Router0's physical interface `GigabitEthernet0/0` was initially `administratively down`, so it was enabled:

```cisco
enable
configure terminal
interface gigabitEthernet 0/0
 no shutdown
 exit
end
show ip interface brief
```

On Switch0, the router-facing port was configured as a trunk:

```cisco
configure terminal
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 exit
end
show interfaces trunk
```

The trunk verification returned `802.1q`, `trunking`, and VLANs `10,20` as allowed, active, and forwarding.

**Evidence:** [Router physical interface enabled](screenshots/004-router-confirm.webp) · [Operational trunk verification](screenshots/004-switch-verify-connections.webp)

### 4. Configure Router-on-a-Stick

Router0 uses two logical subinterfaces over its single physical connection to the switch:

```cisco
configure terminal
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 exit
end
show ip interface brief
```

Both subinterfaces were confirmed **up/up** in the lab's CLI output. They provide the default gateways for their respective VLANs.

[Evidence — Gi0/0.10 subinterface configuration](screenshots/006-router-confirm.webp)

### 5. Configure the office PCs and internal server

All three endpoints were configured with static IP addresses and the gateways in the addressing table above using **Desktop → IP Configuration**.

**Evidence:** [PC0 IPv4 settings](screenshots/007-pcs-config.webp) · [Server0 IPv4 settings](screenshots/008-server-config.webp)

## Validation and Results

### Test 1 — PC0 reaches its default gateway

From PC0:

```cmd
ping 192.168.10.1
```

**Observed:** `4 sent / 4 received / 0 lost (0% loss)`.

This verifies successful ICMP reachability from PC0 in VLAN 10 to Router0's `Gi0/0.10` address.

![PC0 ping to VLAN 10 default gateway](screenshots/009-pc0-ping.webp)

### Test 2 — PC0 reaches Server0 across VLANs

From PC0:

```cmd
ping 192.168.20.10
```

**Observed:** `4 sent / 3 received / 1 lost (25% loss)`; the first request timed out, followed by three replies with `TTL=127`.

The successful replies confirm working **inter-VLAN IP connectivity**. The initial timeout may have been related to address resolution, but this was not independently captured or confirmed.

![Inter-VLAN ping from PC0 to Server0](screenshots/010-pc0-ping.webp)

### Test 3 — HTTP access from both office PCs

On Server0, **Services → HTTP** was enabled. The default Cisco Packet Tracer web page was used; no custom website was required.

Both workstations opened their browser and visited:

```text
http://192.168.20.10
```

**Observed:** The default web page loaded successfully from **PC0** and **PC1**, demonstrating that HTTP application traffic can traverse the VLAN 10 → Router0 → VLAN 20 path.

**Evidence:** [PC0 HTTP access](<screenshots/011-pc0-server(1).webp>) · [PC1 HTTP access](screenshots/011-pc1-server.webp)

![Inter-VLAN HTTP traffic flow](screenshots/x-003.webp)

[View simplified HTTP service flow](screenshots/x-002.webp)

## Key Technical Takeaways

- **VLANs divide a switch into separate Layer 2 broadcast domains.** PC0 and PC1 share VLAN 10, while Server0 belongs to VLAN 20.
- **802.1Q tagging transports multiple VLANs across one physical trunk.** The router-facing switch interface carries VLAN 10 and VLAN 20.
- **Router-on-a-Stick provides Layer 3 connectivity.** Router subinterfaces associate VLAN tags with the respective IP gateways.
- **Reachability is more than a ping.** The lab verified ICMP and successful HTTP access from two clients.
- **Segmentation does not automatically mean access restriction.** Once routing is configured, the VLANs can communicate unless an additional policy (for example, an ACL) limits the traffic. No inter-VLAN ACL was configured in this lab.

## Evidence Index

| File | Evidence |
|---|---|
| [001-switch-config.webp](screenshots/001-switch-config.webp) | Creation of OFFICE and SERVER VLANs |
| [002-switch-vlan10-config.webp](screenshots/002-switch-vlan10-config.webp) | Assignment of PC-facing switch ports to VLAN 10 |
| [003-switch-vlan20-config.webp](screenshots/003-switch-vlan20-config.webp) | Assignment of the server-facing port to VLAN 20 |
| [004-router-confirm.webp](screenshots/004-router-confirm.webp) | Router physical interface enabled and verified |
| [004-switch-verify-connections.webp](screenshots/004-switch-verify-connections.webp) | Switch 802.1Q trunk status |
| [006-router-confirm.webp](screenshots/006-router-confirm.webp) | Router VLAN 10 subinterface creation |
| [007-pcs-config.webp](screenshots/007-pcs-config.webp) | PC0 IP address and default gateway |
| [008-server-config.webp](screenshots/008-server-config.webp) | Server IP address and default gateway |
| [009-pc0-ping.webp](screenshots/009-pc0-ping.webp) | Successful PC0 → default gateway ping |
| [010-pc0-ping.webp](screenshots/010-pc0-ping.webp) | PC0 → Server0 inter-VLAN ping |
| [011-pc0-server(1).webp](<screenshots/011-pc0-server(1).webp>) | Successful HTTP access from PC0 |
| [011-pc1-server.webp](screenshots/011-pc1-server.webp) | Successful HTTP access from PC1 |
| [x-001.webp](screenshots/x-001.webp) | Overall business network topology |
| [x-002.webp](screenshots/x-002.webp) | HTTP service flow diagram |
| [x-003.webp](screenshots/x-003.webp) | HTTP communication path with IPv4 addresses |

## Project Files

```text
LAB007-Small-Business-Network/
├── README.md
├── LAB007-Small-Business-Network.pkt     # Add your Packet Tracer file
└── screenshots/
    ├── 001-switch-config.webp
    ├── 002-switch-vlan10-config.webp
    ├── 003-switch-vlan20-config.webp
    ├── 004-router-confirm.webp
    ├── 004-switch-verify-connections.webp
    ├── 006-router-confirm.webp
    ├── 007-pcs-config.webp
    ├── 008-server-config.webp
    ├── 009-pc0-ping.webp
    ├── 010-pc0-ping.webp
    ├── 011-pc0-server(1).webp
    ├── 011-pc1-server.webp
    ├── x-001.webp
    ├── x-002.webp
    └── x-003.webp
```

*Note: The `.pkt` filename above is suggested; rename the reference or add your existing Packet Tracer project file under its actual filename.*

## Conclusion

**LAB 007 successfully demonstrated a small-business network with VLAN segmentation, an operational 802.1Q trunk, Router-on-a-Stick inter-VLAN routing, and an accessible internal HTTP service.**

The next useful extension would be to control OFFICE-to-SERVER access with an ACL while keeping necessary application traffic available.
