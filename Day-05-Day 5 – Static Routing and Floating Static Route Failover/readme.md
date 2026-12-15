# Day 5 – Static Routing and Floating Static Route Failover

## 1. Objective

The objective of Day 5 was to understand routing between directly connected and remote networks, configure static and default routes, understand route selection, and implement backup routing with automatic failover.

## 2. Routing Fundamentals

Routing is the process of selecting a path to forward IP packets from one network to another.

In this enterprise network:

- Layer 3 switch (DSW1): Performs inter-VLAN routing between departmental networks.
- Router (R1): Connects the internal network to external or remote networks.
- Layer 2 access switches: Connect end-user devices.

## 3. Directly Connected and Remote Networks

A directly connected network is configured on an active router or Layer 3 switch interface.

A remote network is reachable through another router or next-hop device.

For this practical, we simulated a remote network using R1 Loopback0:

- Loopback0 IP: `192.168.60.1`
- Network: `192.168.60.0/24`

## 4. Static Routing

A static route is manually configured to tell a router how to reach a remote network.

### Configuration syntax

`ip route <destination-network> <subnet-mask> <next-hop-IP>`

### DSW1 configuration

`ip route 192.168.60.0 255.255.255.0 10.0.0.1`

This tells DSW1 to forward traffic for `192.168.60.0/24` through R1.

Static routes can also use an exit interface instead of a next-hop IP.

## 5. Default Static Route

A default route is used when no more-specific route matches the destination.

### Configuration

`ip route 0.0.0.0 0.0.0.0 10.0.0.1`

The default route was configured on DSW1.

A default route alone does not provide Internet connectivity. A real ISP connection, appropriate routing, return paths, NAT/PAT where required, and security permissions are also necessary.

## 6. Routing Table and Route Selection

Important routing table codes:

| Code | Meaning |
|---|---|
| C | Connected |
| L | Local |
| S | Static |
| O | OSPF |
| D | EIGRP |
| B | BGP |
| S* | Candidate default static route |

### Longest Prefix Match (LPM)

When multiple routes match a destination, the router selects the route with the longest matching prefix.

For example, a specific `/24` route is preferred over a default `/0` route.

## 7. Administrative Distance (AD)

Administrative Distance indicates the preference of a route source when routes to the same destination prefix compete.

A lower AD is preferred.

Common default values:

| Route source | AD |
|---|---:|
| Connected | 0 |
| Static | 1 |
| EIGRP internal | 90 |
| OSPF | 110 |
| RIP | 120 |

## 8. Routing Metric

A metric helps a routing protocol select the best path among routes learned through that protocol.

Examples:

- OSPF uses cost.
- RIP uses hop count.
- OSPF prefers the lower cost.

## 9. Floating Static Route

A floating static route is a backup static route configured with a higher AD than the primary route.

Example:

- Primary route AD: 1
- Backup route AD: 5

When the primary route becomes unavailable, the backup route can become active. When the primary route becomes available again, the router prefers it.

## 10. Route Summarization

Route summarization combines multiple network routes into a single summary route.

Benefits:
- Reduces routing table entries.
- Makes routing information easier to manage.

A summary that is too broad can include unused networks and cause unnecessary traffic forwarding.

For our five departmental networks, `192.168.0.0/16` covers all five, but also covers many other unused networks. We studied this concept but did not configure this broad summary in the practical.

## 11. Practical Implementation

### Primary link

| Device | Interface | IP address |
|---|---|---|
| R1 | Gi0/0 | 10.0.0.1/30 |
| DSW1 | Fa0/1 | 10.0.0.2/30 |

### Backup link

| Device | Interface | IP address |
|---|---|---|
| R1 | Gi0/1 | 10.0.0.5/30 |
| DSW1 | Fa0/9 | 10.0.0.6/30 |

Both links were configured and verified as operational.

### DSW1 routes to the remote network

Primary:

`ip route 192.168.60.0 255.255.255.0 10.0.0.1`

Backup:

`ip route 192.168.60.0 255.255.255.0 10.0.0.5 5`

### R1 return routes to HR

Primary:

`ip route 192.168.10.0 255.255.255.0 10.0.0.2`

Backup:

`ip route 192.168.10.0 255.255.255.0 10.0.0.6 5`

### Default route on DSW1

`ip route 0.0.0.0 0.0.0.0 10.0.0.1`

## 12. Failover Testing

The following tests were completed:

1. Verified that both primary and backup links were operational.
2. Verified connectivity between DSW1 and R1.
3. Verified that HR-PC1 could ping `192.168.60.1`.
4. Disconnected the primary physical link between R1 Gi0/0 and DSW1 Fa0/1.
5. Verified that the backup route with AD 5 became active.
6. Confirmed that HR-PC1 could still ping `192.168.60.1`.
7. Reconnected the primary link.
8. Verified that the primary route with AD 1 became active again.

**Result:** End-to-end connectivity was maintained during the tested primary-link failure using floating static routes.

## 13. Important Learning: Forward and Return Paths

Successful communication requires both a forward path and a return path.

A packet may reach its destination, but the communication can still fail if the destination has no route back to the source network.

## 14. Conclusion

Day 5 provided practical experience with static routing, default routing, route selection, Administrative Distance, metrics, route summarization, and floating static route failover.

The project successfully demonstrated primary-link failure, backup-route activation, continued connectivity, and recovery to the primary path.

**Note:** The `192.168.60.0/24` network is simulated using a loopback interface. It is not a real Internet connection.
