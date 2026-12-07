# Day 6 – TCP, UDP and Common Network Ports

## 1. What is TCP?

TCP stands for Transmission Control Protocol.

- Connection-oriented protocol.
- Reliable data transmission.
- Ensures packets arrive in the correct order.
- Uses acknowledgements.
- Retransmits lost packets.

**Examples:** HTTPS, SSH, FTP.

## 2. What is UDP?

UDP stands for User Datagram Protocol.

- Connectionless protocol.
- Faster communication with less overhead.
- Does not guarantee delivery.
- Does not guarantee packet order.
- No acknowledgement mechanism by default.

**Examples:** DNS queries, online gaming, live streaming.

## 3. TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable | No delivery guarantee |
| Slower overhead | Lower overhead |
| Ordered delivery | No ordering guarantee |
| Acknowledgements | No acknowledgements by default |

## 4. Common Network Ports

| Port | Protocol / Service |
|---|---|
| 20, 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 3306 | MySQL |
| 3389 | RDP |

## 5. Why are ports important in cybersecurity?

- Identify services running on a system.
- Help analysts investigate network traffic.
- Help identify potentially exposed services.
- Support firewall configuration.
- Help detect suspicious network activity.

## 6. Practical Learning

Commands to explore network connections:

```bash
netstat -an
```

Windows:

```cmd
netstat -ano
```

Linux:

```bash
ss -tuln
```

## 7. Day 6 Summary

Today I learned about TCP, UDP, their differences, common network ports and their importance in cybersecurity and network analysis.

**Learning Path:** Cybersecurity – Blue Team / SOC Analyst