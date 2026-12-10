# Day 4 – Inter-VLAN Routing Implementation

## 1. Objective

The objective of Day 4 was to implement inter-VLAN routing using a Cisco Catalyst 3560 Multilayer Switch (DSW1), enabling communication between five departmental networks.

## 2. Network Architecture

Inter-VLAN routing was implemented using Switched Virtual Interfaces (SVIs) on the multilayer switch.

**Departmental VLANs:**

| Department | VLAN ID | Network | Default Gateway |
|---|---:|---|---|
| HR | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Finance | 20 | 192.168.20.0/24 | 192.168.20.1 |
| IT | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Sales | 40 | 192.168.40.0/24 | 192.168.40.1 |
| Management | 50 | 192.168.50.0/24 | 192.168.50.1 |

## 3. SVI Configuration

Configured one SVI for each departmental VLAN on DSW1.

```cisco
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown

interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown

interface vlan 40
 ip address 192.168.40.1 255.255.255.0
 no shutdown

interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
```

## 4. Enable Layer 3 Routing

Enabled IP routing on the multilayer switch.

```cisco
configure terminal
ip routing
end
```

This allows DSW1 to route packets between different VLANs.

## 5. PC IP Addressing

Configured all 25 PCs with static IPv4 addresses.

| Department | PC IP Address Range | Subnet Mask |
|---|---|---|
| HR | 192.168.10.10 – 192.168.10.14 | 255.255.255.0 |
| Finance | 192.168.20.10 – 192.168.20.14 | 255.255.255.0 |
| IT | 192.168.30.10 – 192.168.30.14 | 255.255.255.0 |
| Sales | 192.168.40.10 – 192.168.40.14 | 255.255.255.0 |
| Management | 192.168.50.10 – 192.168.50.14 | 255.255.255.0 |

Each PC was configured with its respective departmental SVI as its default gateway.

## 6. Verification Commands

The following commands were used to verify the implementation:

```cisco
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
show running-config
```

## 7. Routing Table Verification

Verified five directly connected departmental networks in the routing table.

```text
C 192.168.10.0/24 is directly connected, Vlan10
C 192.168.20.0/24 is directly connected, Vlan20
C 192.168.30.0/24 is directly connected, Vlan30
C 192.168.40.0/24 is directly connected, Vlan40
C 192.168.50.0/24 is directly connected, Vlan50
```

All five SVIs were verified as UP/UP.

## 8. Connectivity Testing

Successfully tested:

- Communication between PCs within the same VLAN.
- Communication between HR and Finance.
- Communication between HR and IT.
- Communication between HR and Sales.
- Communication between HR and Management.
- Reverse communication between Finance and HR.

## 9. Concepts Learned

- Inter-VLAN routing
- Switched Virtual Interfaces (SVI)
- Layer 3 switching
- Default gateway
- IP routing
- Connected routes
- Static routes
- Default routes
- Longest Prefix Match (LPM)
- Routing table verification
- Basic network troubleshooting

## 10. Outcome

Successfully implemented inter-VLAN routing across five departmental VLANs using a multilayer switch.

All 25 PCs received static IP configurations, and intra-VLAN and inter-VLAN connectivity tests were successful.

**Next Step:** Continue with the next phase of enterprise network implementation and routing concepts.
