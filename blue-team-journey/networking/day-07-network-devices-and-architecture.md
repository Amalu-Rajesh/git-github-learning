# Day 07 – Network Devices and Network Architecture

## 1. Introduction

Network devices are hardware components used to connect computers and other devices and enable communication between them.

Network architecture refers to the overall design and structure of a computer network, including its devices, connections, protocols and communication methods.

Understanding network devices and architecture is important for network administration and cybersecurity.

---

## 2. Network Devices

### 2.1 Hub

**Definition:**

A hub is a basic networking device that connects multiple devices in a network and broadcasts incoming data to all connected ports.

**Functions:**
- Connects multiple devices.
- Broadcasts data to all connected devices.
- Operates at the Physical Layer (Layer 1) of the OSI model.

**Security concern:**
Because a hub broadcasts traffic to all connected devices, it provides less privacy and security than a switch.

### 2.2 Switch

**Definition:**

A switch is a networking device that connects multiple devices within a LAN and forwards data to the correct destination using MAC addresses.

**Functions:**
- Connects devices in a LAN.
- Uses MAC addresses to forward frames.
- Reduces unnecessary network traffic.
- Operates mainly at the Data Link Layer (Layer 2).

**Security concern:**
Attackers may attempt MAC flooding or ARP spoofing attacks against switched networks.

### 2.3 Router

**Definition:**

A router is a networking device that connects different networks and forwards packets based on IP addresses.

**Functions:**
- Connects different networks.
- Selects suitable routes for data transmission.
- Forwards packets using IP addresses.
- Commonly connects a LAN to the internet.
- Operates at the Network Layer (Layer 3).

**Security concern:**
Misconfigured routers, weak passwords and outdated firmware can create security vulnerabilities.

### 2.4 Modem

**Definition:**

A modem is a device that converts signals to enable communication over an internet service provider's transmission medium.

**Functions:**
- Connects a network to an internet service provider.
- Converts signals for transmission.
- Provides internet connectivity.

### 2.5 Repeater

**Definition:**

A repeater is a networking device that regenerates or retransmits signals to extend the communication distance of a network.

**Functions:**
- Regenerates signals.
- Extends network coverage.
- Operates at the Physical Layer (Layer 1).

### 2.6 Bridge

**Definition:**

A bridge is a networking device that connects two or more LAN segments and filters traffic using MAC addresses.

**Functions:**
- Connects network segments.
- Filters network traffic.
- Reduces unnecessary traffic between segments.
- Operates at the Data Link Layer (Layer 2).

### 2.7 Gateway

**Definition:**

A gateway is a device or system that connects different networks and can translate between different communication protocols.

**Functions:**
- Connects different networks.
- Can translate between different protocols.
- Acts as an entry and exit point between networks.

### 2.8 Firewall

**Definition:**

A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

**Functions:**
- Blocks unauthorized network access.
- Allows permitted traffic.
- Filters incoming and outgoing traffic.
- Helps protect networks from cyber threats.

**Types of firewalls:**
1. Packet Filtering Firewall
2. Stateful Inspection Firewall
3. Proxy Firewall
4. Next-Generation Firewall (NGFW)

**Blue Team importance:**

SOC analysts examine firewall logs to identify suspicious connections, blocked traffic and possible unauthorized access attempts.

---

## 3. Comparison of Network Devices

| Device | Main Function | OSI Layer |
|---|---|---|
| Hub | Broadcasts data | Layer 1 |
| Switch | Forwards frames using MAC addresses | Layer 2 |
| Router | Routes packets using IP addresses | Layer 3 |
| Repeater | Regenerates signals | Layer 1 |
| Bridge | Connects LAN segments | Layer 2 |
| Firewall | Filters network traffic | Depends on firewall type |
| Gateway | Connects different networks | Depends on implementation |
| Modem | Converts communication signals | Depends on technology |

---

## 4. Network Architecture

### Definition

Network architecture is the overall design and structure of a computer network that describes how devices are connected and how they communicate with each other.

### 4.1 Client-Server Architecture

**Definition:**

Client-server architecture is a network model in which client devices request services or resources from a central server.

**Examples:**
- Web browsing.
- Email services.
- File sharing.
- Database applications.

**Advantages:**
- Centralized management.
- Better control over resources.
- Easier data backup.
- Centralized security management.

**Disadvantages:**
- Server failure can affect many clients.
- Requires server maintenance.
- Can be expensive to establish.

### 4.2 Peer-to-Peer (P2P) Architecture

**Definition:**

Peer-to-peer architecture is a network model in which devices communicate and share resources directly without depending on a dedicated central server.

**Advantages:**
- Easy to set up.
- Low cost.
- No dedicated server required.

**Disadvantages:**
- Difficult to manage centrally.
- Security management can be challenging.
- Data backup is less centralized.

### 4.3 Three-Tier Architecture

Three-tier architecture divides an application into three separate layers.

1. Presentation Layer: Provides the user interface.
2. Application Layer: Processes business logic.
3. Database Layer: Stores and manages data.

**Example:** An online shopping application.

---

## 5. Types of Network Topologies

Network topology refers to the physical or logical arrangement of devices and connections in a network.

### 5.1 Bus Topology

All devices are connected to a single main communication cable.

**Advantages:**
- Simple to install.
- Low cost for small networks.

**Disadvantages:**
- Failure of the main cable can affect the entire network.
- Performance decreases as traffic increases.

### 5.2 Star Topology

All devices are connected to a central device such as a switch.

**Advantages:**
- Easy to manage.
- Easy to identify individual connection failures.
- Failure of one endpoint cable usually does not affect other devices.

**Disadvantages:**
- Failure of the central switch can affect the entire network.
- Requires more cabling.

### 5.3 Ring Topology

Devices are connected in a circular arrangement, where each device connects to its neighboring devices.

**Advantages:**
- Organized data transmission.
- Can provide predictable access in some ring technologies.

**Disadvantages:**
- A connection failure can disrupt a basic single ring.
- Troubleshooting can be difficult.

### 5.4 Mesh Topology

Devices are connected through multiple links, providing alternative communication paths.

**Advantages:**
- High reliability.
- Multiple communication paths.
- Better fault tolerance.

**Disadvantages:**
- Expensive to install.
- Complex configuration.

### 5.5 Tree Topology

A hierarchical network structure that combines multiple star networks.

**Advantages:**
- Easy to expand.
- Suitable for large networks.
- Supports hierarchical management.

**Disadvantages:**
- Failure of a major backbone or central component can affect multiple segments.
- Requires more configuration.

---

## 6. Types of Networks

### LAN – Local Area Network

A LAN connects devices within a limited geographical area, such as a home, office or college.

### MAN – Metropolitan Area Network

A MAN connects multiple networks across a city or metropolitan area.

### WAN – Wide Area Network

A WAN connects networks over large geographical distances, often across countries or continents.

**Example:** The Internet is the largest example of a WAN.

### WLAN – Wireless Local Area Network

A WLAN connects devices wirelessly within a limited geographical area, commonly using Wi-Fi.

---

## 7. Network Segmentation

**Definition:**

Network segmentation is the process of dividing a large network into smaller sections to improve performance, management and security.

**Benefits:**
- Limits unauthorized access.
- Reduces the spread of attacks.
- Improves network performance.
- Helps isolate compromised devices.
- Supports access control.

**Blue Team importance:**

If one device is compromised, network segmentation can help prevent attackers from easily accessing other network segments.

---

## 8. Importance in Cybersecurity

Understanding network devices and architecture helps Blue Team professionals:

1. Identify suspicious network traffic.
2. Understand how devices communicate.
3. Investigate firewall and router logs.
4. Identify unauthorized network access.
5. Understand network segmentation.
6. Detect possible lateral movement.
7. Identify weak network configurations.

---

## 9. Day 7 Summary

Today I learned about:

- Network devices: Hub, Switch, Router, Modem, Repeater, Bridge, Gateway and Firewall.
- Network architectures: Client-Server, Peer-to-Peer and Three-Tier.
- Network topologies: Bus, Star, Ring, Mesh and Tree.
- Network types: LAN, MAN, WAN and WLAN.
- Network segmentation and its security importance.

These concepts are essential for understanding network infrastructure and developing Blue Team / SOC Analyst skills.

**Learning Progress:** Day 7 Completed

**Category:** Cybersecurity – Networking Fundamentals

**Next Topic:** Day 8 – Introduction to Network Traffic Analysis and Wireshark