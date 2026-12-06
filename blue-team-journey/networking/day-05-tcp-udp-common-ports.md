# Day 05 – TCP, UDP & Common Network Ports

**Category:** Networking  
**Learning Path:** Blue Team / Cybersecurity  
**Day:** 05

## 1. What is TCP?

TCP stands for Transmission Control Protocol.

It is a connection-oriented protocol that provides reliable communication between devices over a network.

### Features of TCP
- Connection-oriented.
- Reliable data transmission.
- Delivers data in the correct order.
- Uses acknowledgements.
- Performs error detection and retransmission.

### Examples
- HTTPS
- HTTP
- SSH
- FTP
- SMTP

## 2. What is UDP?

UDP stands for User Datagram Protocol.

It is a connectionless protocol that sends data without establishing a connection beforehand.

### Features of UDP
- Connectionless communication.
- Faster and has lower overhead than TCP in many situations.
- No guarantee of delivery.
- No guarantee of packet order.
- No retransmission mechanism built into UDP itself.

### Examples
- DNS queries (commonly)
- Online gaming
- Live video streaming
- Voice communication

## 3. Difference Between TCP and UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable delivery | No delivery guarantee |
| Uses acknowledgements | No built-in acknowledgements |
| Maintains data order | No ordering guarantee |
| Higher overhead | Lower overhead |
| Used for reliable transfers | Used for low-latency communication |

## 4. TCP Three-Way Handshake

TCP establishes a connection using three steps:

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges the request.
3. ACK – Client confirms the connection.

This process establishes a TCP connection.

## 5. What are Network Ports?

A network port is a logical number used to identify a specific service or application communicating over a network.

Port numbers range from 0 to 65535.

## 6. Common Network Ports

| Port | Protocol/Service | Purpose |
|---|---|---|
| 20 | FTP | Data transfer |
| 21 | FTP | File transfer control |
| 22 | SSH | Secure remote access |
| 23 | Telnet | Remote terminal access |
| 25 | SMTP | Sending emails |
| 53 | DNS | Domain name resolution |
| 67 | DHCP | Server port |
| 68 | DHCP | Client port |
| 80 | HTTP | Web communication |
| 110 | POP3 | Receiving emails |
| 123 | NTP | Time synchronization |
| 143 | IMAP | Email access |
| 161 | SNMP | Network management |
| 443 | HTTPS | Secure web communication |
| 445 | SMB | File and printer sharing |
| 3389 | RDP | Remote desktop access |

Note: These are commonly associated default ports. Many services can use different ports or both TCP and UDP, depending on configuration.

## 7. TCP and UDP in Cybersecurity

Understanding TCP and UDP helps Blue Team analysts:

- Monitor network traffic.
- Identify suspicious connections.
- Investigate unusual port activity.
- Detect unauthorized services.
- Analyze network packets.
- Investigate potential network attacks.

## 8. Practical Commands

### Check listening ports
```bash
ss -tuln
```

### Display network connections
```bash
ss -tunap
```

### Test DNS resolution
```bash
nslookup google.com
```

### Check connectivity
```bash
ping -c 4 google.com
```

## 9. Key Takeaways

- TCP provides reliable, connection-oriented communication.
- UDP provides connectionless communication.
- Ports identify network services.
- Port 22 is commonly used by SSH.
- Port 53 is commonly used by DNS.
- Port 80 is commonly used by HTTP.
- Port 443 is commonly used by HTTPS.
- Understanding ports is important for SOC monitoring.

## 10. Learning Outcome

Today I learned about TCP, UDP, their differences, the TCP three-way handshake and common network ports.

These concepts are essential for understanding network traffic and defensive cybersecurity operations.

**Status:** Completed / In Progress