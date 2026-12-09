# Day 3 – VLAN Implementation and Trunk Configuration

## Project: Enterprise Network Design, Implementation & Troubleshooting

### Objective
To implement VLAN-based network segmentation for TechNova Solutions and configure trunk links between the access switches and the distribution switch.

### 1. VLAN Design

Created five departmental VLANs:

| Department | VLAN ID |
|---|---:|
| HR | 10 |
| Finance | 20 |
| IT | 30 |
| Sales | 40 |
| Management | 50 |

### 2. VLAN Configuration

Created the required VLANs on the distribution switch (DSW1) and corresponding access switches.

Example configuration:

```bash
enable
configure terminal
vlan 10
name HR
exit
```

### 3. Access Port Configuration

Assigned employee PC ports Fa0/2–Fa0/6 to their respective departmental VLANs.

Example – HR switch:

```bash
interface range fastEthernet 0/2-6
switchport mode access
switchport access vlan 10
```

### 4. Trunk Configuration

Configured trunk links between DSW1 and all five departmental access switches.

| Connection | DSW1 Port | Access Switch Port |
|---|---|---|
| HR | Fa0/4 | SW-HR Fa0/1 |
| Finance | Fa0/5 | SW-FINANCE Fa0/1 |
| IT | Fa0/6 | SW-IT Fa0/1 |
| Sales | Fa0/7 | SW-SALES Fa0/1 |
| Management | Fa0/8 | SW-MANAGEMENT Fa0/1 |

Configured IEEE 802.1Q trunking.

Example:

```bash
interface fastEthernet 0/4
switchport trunk encapsulation dot1q
switchport mode trunk
```

### 5. Important Concepts Learned

- VLANs and broadcast domains
- Access ports and trunk ports
- IEEE 802.1Q VLAN tagging
- Native VLAN
- Allowed VLAN lists
- Dynamic Trunking Protocol (DTP)
- VLAN and trunk troubleshooting
- MAC address learning
- Introduction to Spanning Tree Protocol (STP)
- Inter-VLAN routing fundamentals

### 6. Verification Commands

```bash
show vlan brief
show interfaces trunk
show interfaces status
show interfaces fa0/1 switchport
show mac address-table
show cdp neighbors
show spanning-tree vlan 10
```

### 7. Practical Testing

**Test 1: Same-VLAN communication**

Successfully tested connectivity between HR-PC1 and HR-PC2 in VLAN 10.

Result: Successful ping.

**Test 2: Different-VLAN communication**

Tested communication from HR to Finance.

Result: Communication unsuccessful at this stage because inter-VLAN routing has not yet been configured. The default gateways and Layer 3 routing are still pending.

### 8. Learning Outcome

Successfully created five departmental VLANs, assigned access ports, configured five trunk links and verified trunk operation using Cisco IOS commands.

### 9. Next Steps

- Configure Switch Virtual Interfaces (SVIs).
- Enable inter-VLAN routing.
- Configure default gateways.
- Test communication between departments.

**Project Status:** Day 3 completed – VLAN implementation and trunk configuration.
