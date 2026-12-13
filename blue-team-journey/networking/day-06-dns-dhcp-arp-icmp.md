# Day 06 – DNS, DHCP, ARP and ICMP

## 1. Introduction

DNS, DHCP, ARP and ICMP are important networking protocols used for communication between devices on a network.

They perform different functions:

- DNS translates domain names into IP addresses.
- DHCP automatically assigns IP addresses to devices.
- ARP finds the MAC address associated with an IPv4 address on a local network.
- ICMP is used for network error reporting and diagnostics.

---

## 2. DNS (Domain Name System)

### Definition

DNS (Domain Name System) is a protocol that translates human-readable domain names into IP addresses.

It helps users access websites without remembering their IP addresses.

### Example

When we enter:

`www.google.com`

DNS finds the corresponding IP address so the browser can connect to the server.

### How DNS works

1. The user enters a domain name in the browser.
2. The computer checks its local DNS cache.
3. If the address is not cached, it queries a DNS resolver.
4. The resolver contacts the necessary DNS servers.
5. The IP address is returned.
6. The browser connects to the destination server.

### Types of DNS records

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| CNAME | Creates an alias for another domain name |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text information, often used for verification and email security |

### DNS port

- UDP port 53 – Common DNS queries.
- TCP port 53 – Used for larger responses and zone transfers, among other cases.

### DNS security threats

1. DNS Spoofing: Providing false DNS information to redirect users.
2. DNS Cache Poisoning: Injecting false records into a DNS cache.
3. DNS Tunneling: Using DNS queries and responses to carry hidden data.
4. DNS Hijacking: Redirecting DNS requests to malicious DNS servers.

### Blue Team perspective

Security analysts monitor unusual DNS requests, suspicious domains, unexpected DNS traffic and possible DNS tunneling activities.

---

## 3. DHCP (Dynamic Host Configuration Protocol)

### Definition

DHCP is a network protocol that automatically assigns IP addresses and other network configuration information to devices.

It reduces the need to manually configure every device.

### Information provided by DHCP

- IP address
- Subnet mask
- Default gateway
- DNS server address
- Lease duration

### DORA Process

DHCP uses a four-step process called DORA.

1. Discover: The client broadcasts a message to find available DHCP servers.
2. Offer: The DHCP server offers an IP address to the client.
3. Request: The client requests the offered IP address.
4. Acknowledge: The server confirms the IP address assignment.

### DHCP ports

- UDP port 67 – DHCP server.
- UDP port 68 – DHCP client.

### DHCP security threats

1. Rogue DHCP Server: An unauthorized DHCP server provides incorrect network settings.
2. DHCP Starvation Attack: An attacker exhausts the available IP address pool by making many requests.
3. IP Configuration Manipulation: Incorrect gateway or DNS information can redirect network traffic.

### Blue Team perspective

Security analysts monitor unauthorized DHCP servers, unusual DHCP requests and suspicious IP address assignments.

---

## 4. ARP (Address Resolution Protocol)

### Definition

ARP is a protocol used in IPv4 networks to find the MAC address associated with a known IP address on a local network.

It helps devices communicate within the same local network.

### How ARP works

1. A device wants to communicate with another device on its local network.
2. It checks its ARP cache for the destination IP address.
3. If the MAC address is unknown, it broadcasts an ARP Request.
4. The device with the matching IP address sends an ARP Reply containing its MAC address.
5. The sender stores the mapping in its ARP cache.

### Types of ARP messages

- ARP Request: Asks which device owns a particular IP address.
- ARP Reply: Provides the corresponding MAC address.

### ARP security threats

1. ARP Spoofing: An attacker sends fake ARP messages to associate their MAC address with another device's IP address.
2. ARP Poisoning: False ARP information is inserted into a device's ARP cache.
3. Man-in-the-Middle Attack: An attacker may intercept communication between two devices using ARP poisoning.

### Blue Team perspective

Security analysts monitor unexpected IP-to-MAC address changes and suspicious ARP replies to identify possible ARP spoofing attacks.

---

## 5. ICMP (Internet Control Message Protocol)

### Definition

ICMP is a network-layer protocol used for error reporting and network diagnostics.

It helps devices identify network communication problems.

### Functions of ICMP

- Reports network errors.
- Helps identify unreachable destinations.
- Supports network troubleshooting.
- Provides diagnostic information.

### Common ICMP messages

1. Echo Request: Sent to check whether a destination is reachable.
2. Echo Reply: Sent in response to an Echo Request.
3. Destination Unreachable: Indicates that a destination cannot be reached.
4. Time Exceeded: Indicates that a packet's TTL has expired.

### Common ICMP tools

**Ping:**

Used to test connectivity between two devices using ICMP Echo Request and Echo Reply messages.

Example:

`ping 8.8.8.8`

**Traceroute / Tracert:**

Used to identify the network path taken by packets to reach a destination. It commonly uses TTL expiration responses.

Example:

`tracert google.com` (Windows)

`traceroute google.com` (Linux)

### ICMP security threats

1. ICMP Flood Attack: Sending excessive ICMP traffic to overwhelm a target.
2. Ping Sweep: Sending ICMP requests to discover active devices on a network.
3. ICMP Tunneling: Using ICMP packets to carry hidden data.

### Blue Team perspective

Security analysts monitor unusual ICMP traffic, excessive echo requests and unexpected communication patterns.

---

## 6. Comparison of DNS, DHCP, ARP and ICMP

| Protocol | Main Function |
|---|---|
| DNS | Converts domain names into IP addresses |
| DHCP | Automatically assigns IP addresses |
| ARP | Finds MAC addresses using IPv4 addresses |
| ICMP | Network error reporting and diagnostics |

## 7. Important Ports and Protocol Details

| Protocol | Port / Type |
|---|---|
| DNS | UDP/TCP 53 |
| DHCP Server | UDP 67 |
| DHCP Client | UDP 68 |
| ARP | No TCP/UDP port; uses Ethernet protocol type 0x0806 |
| ICMP | No TCP/UDP port; IPv4 protocol number 1 |

## 8. Practical Commands

### 1. Check DNS resolution

Windows:

`nslookup google.com`

Linux:

`nslookup google.com`

### 2. Check IP configuration

Windows:

`ipconfig /all`

Linux:

`ip addr`

### 3. View ARP cache

Windows:

`arp -a`

Linux:

`ip neigh`

### 4. Test network connectivity

Windows / Linux:

`ping 8.8.8.8`

### 5. Trace network route

Windows:

`tracert google.com`

Linux:

`traceroute google.com`

## 9. Importance in Cybersecurity

Understanding these protocols helps cybersecurity professionals:

- Detect suspicious DNS queries and malicious domains.
- Identify rogue DHCP servers.
- Detect ARP spoofing and poisoning.
- Investigate unusual ICMP traffic.
- Troubleshoot network connectivity.
- Understand network communication during security investigations.

## 10. Day 6 Summary

Today I learned about four important networking protocols:

- DNS – Resolves domain names into IP addresses.
- DHCP – Automatically assigns IP addresses and network settings.
- ARP – Resolves IPv4 addresses into MAC addresses on a local network.
- ICMP – Helps with network diagnostics and error reporting.

These protocols are important for understanding network communication and identifying suspicious activities as a Blue Team / SOC Analyst.

---

**Learning Progress:** Day 6 Completed  
**Category:** Cybersecurity – Networking Fundamentals  
**Next Topic:** Day 7 – Network Traffic Analysis and Wireshark Basicst