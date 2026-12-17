# Day 06 – Routing Fundamentals

## Project: Enterprise Network Design, Implementation & Troubleshooting

### 1. Objective

Understand the fundamentals of Layer 3 routing and implement communication between two different IP networks using a Cisco router.

### 2. Routing Fundamentals

**What is Routing?**

Routing is the process of selecting a path for packets to travel from one IP network to another.

**Why is routing required?**

- Communication between different IP networks.
- Connecting different departments.
- Selecting the appropriate forwarding path.
- Supporting network segmentation and scalability.

### 3. Router Architecture

Main router components:

| Component | Function |
|---|---|
| CPU | Processes routing and control operations |
| RAM | Stores running configuration and temporary data |
| NVRAM | Stores startup configuration |
| Flash | Stores IOS software |
| ROM | Stores bootstrap and recovery software |
| Interfaces | Connect the router to networks |

### 4. Router Interfaces

Physical interfaces:
- GigabitEthernet0/0
- GigabitEthernet0/1
- FastEthernet0/0
- Serial interfaces

Logical interfaces:
- Loopback interfaces
- Subinterfaces
- Switch Virtual Interfaces (SVIs)

Useful commands:

```bash
show ip interface brief
interface gigabitEthernet 0/0
no shutdown
```

### 5. Packet Forwarding Process

Example:

- Source: 192.168.10.10
- Destination: 192.168.20.10

Packet journey:

1. Source PC identifies that the destination belongs to a different network.
2. It forwards the Ethernet frame to its default gateway.
3. The router receives the frame.
4. The router examines the destination IP address.
5. It checks its routing table.
6. It selects the appropriate outgoing interface.
7. It creates a new Layer 2 frame and forwards the packet.

Important points:

- Destination IP normally remains unchanged during routing, unless NAT is used.
- Source and destination MAC addresses change at each routed hop.
- IPv4 TTL decreases by one at each router.
- IPv4 header checksum is updated when TTL changes.

### 6. Routing Table

A routing table contains information about destination networks and how to reach them.

Command:

```bash
show ip route
```

Important route codes:

| Code | Meaning |
|---|---|
| C | Connected |
| L | Local |
| S | Static |
| O | OSPF |
| D | EIGRP |
| R | RIP |
| B | BGP |

**Connected Route (C):** Represents a network directly connected to an operational router interface.

**Local Route (L):** Represents the router's own interface IP address, normally with a /32 prefix.

### 7. Longest Prefix Match (LPM)

LPM selects the most specific matching route for a destination IP address.

Example:

```text
192.168.0.0/16
192.168.10.0/24
192.168.10.128/25
```

For destination `192.168.10.200`, the router selects:

`192.168.10.128/25`

Reason: All three routes match, but /25 is the longest prefix.

### 8. Default Route and No-Route Behavior

A default route is used when no more-specific matching route exists.

Example:

```bash
ip route 0.0.0.0 0.0.0.0 <next-hop>
```

If no matching route or default route exists, the router drops the packet and may send an ICMP Destination Unreachable message.

### 9. Forward Path and Return Path

Successful communication requires both:

- Forward path: Request travels to the destination.
- Return path: Reply travels back to the source.

A missing return route can cause communication failure even when the request reaches the destination.

---

## 10. Practical Implementation – Lab 1

### Topology

Two LANs connected through one Cisco 2911 router.

Devices:
- 1 Cisco 2911 Router
- 2 Cisco 2960 Switches
- 2 PCs

### IP Addressing Table

| Device | Interface | IP Address |
|---|---|---|
| PC1 | FastEthernet0 | 192.168.10.10/24 |
| R1 | Gi0/0 | 192.168.10.1/24 |
| R1 | Gi0/1 | 192.168.20.1/24 |
| PC2 | FastEthernet0 | 192.168.20.10/24 |

Default gateways:

- PC1: 192.168.10.1
- PC2: 192.168.20.1

### Router Configuration

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

end
```

### Verification Commands

```bash
show ip interface brief
show ip route
```

### Routing Table Observation

```text
C 192.168.10.0/24 is directly connected, GigabitEthernet0/0
L 192.168.10.1/32 is directly connected, GigabitEthernet0/0

C 192.168.20.0/24 is directly connected, GigabitEthernet0/1
L 192.168.20.1/32 is directly connected, GigabitEthernet0/1
```

Both networks were automatically installed as connected routes.

No static or dynamic routing configuration was required.

### Connectivity Testing

From PC1:

```bash
ping 192.168.20.10
```

From PC2:

```bash
ping 192.168.10.10
```

**Result:** Successful communication in both directions.

---

## 11. Troubleshooting Exercise – Interface Failure

Tested the following command:

```bash
interface gigabitEthernet 0/1
shutdown
```

Observation:
- Gi0/1 became administratively down.
- The connected route 192.168.20.0/24 disappeared from the active routing table.
- Communication to LAN 2 failed.

Recovery:

```bash
interface gigabitEthernet 0/1
no shutdown
```

Observation:
- Interface returned to up/up.
- Connected route reappeared.
- Communication was restored.

## 12. Key Learnings

1. Understood routing fundamentals and router architecture.
2. Learned how routers forward packets between networks.
3. Understood connected and local routes.
4. Practised routing table verification.
5. Understood Longest Prefix Match.
6. Learned default route and no-route behavior.
7. Understood forward and return path routing.
8. Implemented inter-network communication using a Cisco router.
9. Practised interface failure and recovery troubleshooting.

## 13. Conclusion

Successfully implemented routing between two different IP networks using a Cisco 2911 router.

Verified connected and local routes, tested bidirectional communication, and performed interface failure and recovery troubleshooting in Cisco Packet Tracer.

**Day 06 Status: Completed**
