# Day 02 – Network Fundamentals and Transport Layer

## Project
Enterprise Network Design, Implementation & Troubleshooting

## Objective
Understand how devices communicate within a network, how Ethernet frames are forwarded, how IP addresses are used, and how TCP and UDP support application communication.

## 1. IPv4 Addressing

Studied:
- IPv4 address structure (32 bits).
- Four octets, with 8 bits per octet.
- Binary-to-decimal and decimal-to-binary conversion.
- Network ID and Host ID.
- Subnet masks and CIDR notation.
- Subnetting and VLSM fundamentals.

Example:

| Parameter | Value |
|---|---|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| CIDR | /24 |
| Network Address | 192.168.10.0 |
| Host Address | 192.168.10.10 |

## 2. PC IP Configuration and Connectivity Testing

Configured static IPv4 addresses on HR-PC1 and HR-PC2 in Cisco Packet Tracer.

**HR-PC1**
- IP Address: 192.168.10.10
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.10.1

**HR-PC2**
- IP Address: 192.168.10.20
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.10.1

Connectivity was tested using:

```bash
ipconfig
ping 192.168.10.20
```

**Result:** Successful connectivity between HR-PC1 and HR-PC2 (4 packets sent, 4 received, 0% packet loss).

## 3. ARP – Address Resolution Protocol

Studied:
- Purpose of ARP.
- Mapping IPv4 addresses to MAC addresses.
- ARP Request and ARP Reply.
- Broadcast ARP requests.
- Dynamic ARP cache entries.

Practical command:

```bash
arp -a
```

Observed the IP-to-MAC mapping in the PC's ARP table.

## 4. Ethernet and MAC Address Table

Studied:
- Ethernet frame structure.
- Source and Destination MAC addresses.
- EtherType.
- Payload and Frame Check Sequence (FCS).
- Minimum and maximum standard Ethernet frame sizes.
- Switch MAC address learning and forwarding.
- Unknown unicast flooding and broadcast forwarding.
- CAM (Content Addressable Memory).

Cisco IOS commands practised:

```bash
show mac address-table
show interfaces status
```

Observed dynamically learned MAC addresses and their associated switch ports.

## 5. OSI Model and Encapsulation

Studied all seven OSI layers:

1. Physical
2. Data Link
3. Network
4. Transport
5. Session
6. Presentation
7. Application

Understood encapsulation:

Application Data → TCP Segment / UDP Datagram → IP Packet → Ethernet Frame → Bits

Also studied decapsulation at the receiving device.

## 6. Transport Layer – TCP and UDP

### TCP – Transmission Control Protocol

Studied:
- Connection-oriented communication.
- Reliable and ordered byte-stream delivery.
- TCP three-way handshake.
- SYN, ACK and FIN flags.
- RST, PSH and URG flags.
- Sequence and acknowledgement numbers.
- TCP header structure.
- Window size and flow control.
- Retransmission fundamentals.
- Flow control vs congestion control.

TCP header:
- Minimum: 20 bytes
- Maximum: 60 bytes

### UDP – User Datagram Protocol

Studied:
- Connectionless communication.
- UDP header structure.
- Source Port and Destination Port.
- Length and Checksum.
- UDP header size: 8 bytes.
- TCP vs UDP differences and common applications.

## 7. Common Port Numbers

| Service | Port | Transport |
|---|---:|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP (HTTP/1.1 and HTTP/2) |
| SSH | 22 | TCP |
| DNS | 53 | UDP and TCP |
| DHCP | 67/68 | UDP |
| SMTP | 25 | TCP |

## 8. Practical Commands Learned

```bash
ipconfig
ping 192.168.10.20
arp -a
show mac address-table
show interfaces status
```

## Day 02 Outcome

- Configured static IPv4 addresses on two PCs.
- Verified connectivity using ICMP ping.
- Examined ARP cache entries.
- Inspected dynamically learned switch MAC addresses.
- Learned Ethernet frame forwarding.
- Studied OSI encapsulation and transport-layer communication.
- Understood TCP and UDP header fundamentals.

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Next Step – Day 03

VLANs (Virtual Local Area Networks):
- Why VLANs are required in enterprise networks.
- VLAN creation and assignment.
- Access ports.
- VLAN database and verification.
- Inter-VLAN communication fundamentals.

