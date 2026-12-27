# Day 11 – Wireshark Fundamentals

## Overview
Day 11 of my Cybersecurity Learning Journey focuses on Wireshark Fundamentals and basic network packet analysis.

Wireshark is a free, open-source network protocol analyzer used to capture, inspect and analyze network traffic.

## Learning Objectives
- Understand Wireshark.
- Learn packet capturing.
- Identify the main sections of Wireshark.
- Capture network traffic.
- Understand capture filters and display filters.
- Identify DNS, TCP, UDP and ICMP packets.
- Practise basic packet inspection.

## What is Wireshark?
Wireshark is a network protocol analyzer that captures packets travelling through a network interface and displays their information in a readable format.

## Why is Wireshark Used?
- Network troubleshooting.
- DNS investigation.
- TCP connection analysis.
- Protocol analysis.
- Detecting unusual network activity.
- Understanding network communication.

## Main Sections of Wireshark
1. Menu and Toolbar
2. Interface List
3. Display Filter Bar
4. Packet List
5. Packet Details
6. Packet Bytes

## Packet Capture Process
1. Open Wireshark.
2. Select the active network interface.
3. Start capturing.
4. Generate normal network traffic.
5. Stop the capture.
6. Inspect captured packets.
7. Save the capture as a `.pcapng` file.

## Capture Filter vs Display Filter

### Capture Filter
- Controls which packets are recorded.
- Applied before or during packet capture.

### Display Filter
- Controls which captured packets are displayed.
- Applied after packet capture.
- Does not delete packets from the capture file.

## Common Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `dns` | Displays DNS packets |
| `tcp` | Displays TCP packets |
| `udp` | Displays UDP packets |
| `icmp` | Displays ICMP packets |
| `http` | Displays HTTP packets |
| `ip.addr == 192.168.1.10` | Filters packets by IP address |
| `ip.src == 192.168.1.10` | Filters source IP |
| `ip.dst == 8.8.8.8` | Filters destination IP |
| `tcp.port == 443` | Filters TCP port 443 |

## Common Network Protocols

| Protocol | Purpose |
|---|---|
| DNS | Converts domain names into IP addresses |
| TCP | Reliable network communication |
| UDP | Connectionless communication |
| ICMP | Network diagnostics |
| HTTP | Web communication |
| TLS | Encrypted communication |

## Practical Lab – Packet Capturing

### Objective
To capture and inspect network traffic using Wireshark.

### Steps Performed
1. Opened Wireshark.
2. Selected the active Wi-Fi interface.
3. Started packet capture.
4. Generated normal internet traffic.
5. Applied the DNS filter.
6. Inspected TCP and UDP packets.
7. Identified source and destination IP addresses.
8. Checked packet protocol and length.
9. Saved the packet capture.

### Filters Practised
```text
dns
tcp
udp
icmp
http
tcp.port == 443
```

## What I Learned
- Understanding Wireshark and its purpose.
- Capturing network packets.
- Identifying common network protocols.
- Applying display filters.
- Inspecting packet information.
- Understanding capture filters and display filters.
- Basic network traffic analysis.

## Tools Used
- Wireshark
- Windows
- Kali Linux
- VirtualBox

## Learning Outcome
I gained practical knowledge of Wireshark and learned how to capture, filter and inspect network traffic.

## Safety and Privacy
- Capture only personal or authorized network traffic.
- Do not inspect other people's private network communications.
- Packet captures may contain sensitive information.
- Store capture files securely and sanitize them before sharing.

## Conclusion
This practical session helped me understand network packet capturing and basic traffic analysis using Wireshark.

---

**Cybersecurity Learning Journey**

**Day:** 11  
**Topic:** Wireshark Fundamentals  
**Focus:** Packet Capturing and Display Filters  
**Status:** Learning in Progresss