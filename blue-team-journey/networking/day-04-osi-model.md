# Day 04 – OSI Model

**Category:** Networking  
**Learning Path:** Blue Team / Cybersecurity  
**Day:** 04

## 1. What is the OSI Model?

OSI stands for Open Systems Interconnection.

It is a conceptual framework that explains how data is transmitted between devices over a network.

The OSI model consists of seven layers, and each layer performs a specific function.

## 2. Seven Layers of the OSI Model

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Provides network services to applications |
| 6 | Presentation | Data formatting, encryption and compression |
| 5 | Session | Establishes and manages communication sessions |
| 4 | Transport | End-to-end data delivery |
| 3 | Network | IP addressing and routing |
| 2 | Data Link | MAC addressing and framing |
| 1 | Physical | Transmits raw bits through physical media |

## 3. Explanation of Each Layer

### Layer 7 – Application
- Provides network services to applications.
- Allows users to access network resources.
- Examples: HTTP, HTTPS, DNS, SMTP.

### Layer 6 – Presentation
- Handles data formatting and translation.
- Supports encryption and decryption.
- Handles data compression.
- Examples: JPEG, ASCII, TLS-related encryption functions.

### Layer 5 – Session
- Establishes communication sessions.
- Manages and terminates sessions.
- Maintains communication between devices.

### Layer 4 – Transport
- Provides end-to-end communication.
- Handles segmentation and reassembly.
- Supports reliable and connectionless transmission.
- Protocols: TCP and UDP.

### Layer 3 – Network
- Handles logical addressing.
- Determines routes for data packets.
- Protocols: IP and ICMP.

### Layer 2 – Data Link
- Handles communication within a local network.
- Uses MAC addresses.
- Organizes data into frames.
- Examples: Ethernet and Wi-Fi (IEEE 802.11).

### Layer 1 – Physical
- Transmits raw binary data (bits).
- Deals with cables, connectors and signals.
- Examples: Ethernet cables and radio signals.

## 4. Encapsulation and Decapsulation

**Encapsulation:** The process of adding protocol information to data as it moves down the OSI layers before transmission.

**Decapsulation:** The process of removing protocol information as received data moves up the layers.

Data flow:

Application → Presentation → Session → Transport → Network → Data Link → Physical

## 5. OSI Model and Blue Team Security

Understanding the OSI model helps security analysts:

- Identify suspicious network traffic.
- Understand network attacks.
- Investigate IP addresses and ports.
- Analyze packets using Wireshark.
- Troubleshoot network communication.
- Understand firewalls and network security.

## 6. Practical Commands

### View network interfaces
```bash
ip addr
```

### Test network connectivity
```bash
ping -c 4 google.com
```

### View network connections
```bash
ss -tuln
```

## 7. Key Takeaways

- The OSI model has seven layers.
- Each layer performs a specific networking function.
- TCP and UDP operate at the Transport layer.
- IP operates at the Network layer.
- MAC addressing belongs to the Data Link layer.
- Understanding the OSI model is important for network security and troubleshooting.

## 8. Learning Outcome

Today I learned the seven layers of the OSI model, their functions, encapsulation, decapsulation and their importance in cybersecurity.

**Status:** Completed / In Progress