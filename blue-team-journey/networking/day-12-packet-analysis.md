# Day 12 – Packet Analysis with Wireshark

## 1. Introduction

Packet analysis is the process of examining captured network packets to understand communication between devices.

Wireshark helps analysts inspect network traffic, identify errors and investigate unusual network activity.

## 2. Information to Check in a Packet

- **Time:** When the packet was captured.
- **Source:** IP address sending the packet.
- **Destination:** IP address receiving the packet.
- **Protocol:** Communication protocol such as TCP, UDP, DNS or TLS.
- **Length:** Packet size in bytes.
- **Info:** Short description of the packet.

## 3. Understanding Common Protocols

| Protocol | Purpose |
|---|---|
| DNS | Converts domain names into IP addresses. |
| TCP | Provides reliable communication. |
| UDP | Provides connectionless communication. |
| ICMP | Used for network diagnostics. |
| TLS | Protects communication through encryption. |

## 4. TCP Three-Way Handshake

TCP establishes a connection using three steps:

1. **SYN:** Client requests a connection.
2. **SYN-ACK:** Server acknowledges the request.
3. **ACK:** Client confirms the connection.

Sequence:

Client → Server: SYN  
Server → Client: SYN-ACK  
Client → Server: ACK

## 5. Useful Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `dns.flags.response == 0` | DNS queries |
| `dns.flags.response == 1` | DNS responses |
| `tcp.flags.syn == 1` | TCP SYN packets |
| `tcp.flags.reset == 1` | TCP reset packets |
| `tcp.analysis.retransmission` | TCP retransmissions |
| `icmp.type == 8` | ICMP echo requests |
| `icmp.type == 0` | ICMP echo replies |
| `tls` | TLS traffic |

## 6. Packet Analysis Method

1. Start with a question about the network activity.
2. Open the packet capture in Wireshark.
3. Apply a suitable display filter.
4. Identify source and destination addresses.
5. Inspect protocol details.
6. Check timestamps and packet sequence.
7. Record observations and conclusions.

## 7. Practical Lab – DNS and TCP Analysis

### DNS Analysis

1. Start a short packet capture on your own device.
2. Generate normal DNS activity.
3. Apply the filter:

```text
dns
```

4. Identify a DNS query and its response.
5. Record the queried domain, query type and response status.

### TCP Analysis

Apply this filter:

```text
tcp.flags.syn == 1
```

Identify a SYN packet and note its source, destination and destination port.

Look for the related SYN-ACK and ACK packets.

### Retransmission Analysis

Apply:

```text
tcp.analysis.retransmission
```

Observe whether retransmissions appear and inspect their timing.

A retransmission may indicate packet loss, congestion or network interference. It does not automatically mean an attack.

## 8. Common Packet Observations

| Observation | Possible Explanation |
|---|---|
| DNS query without visible response | Missing, delayed or blocked response |
| Repeated TCP retransmissions | Possible packet loss or congestion |
| TCP RST packet | Connection was reset |
| Failed DNS responses | Possible DNS configuration issue |
| TLS payload unreadable | Application data is encrypted |

## 9. Safety and Privacy

- Capture only traffic on your own device or an authorised network.
- Do not inspect other people's private traffic.
- Do not attempt to bypass encryption.
- Remove sensitive IP addresses, hostnames and personal information before publishing screenshots.
- Protect packet capture files that may contain private information.

## 10. What I Learned

- How to inspect captured network packets.
- How to identify DNS queries and responses.
- How TCP three-way handshake works.
- How to identify TCP retransmissions and reset packets.
- How to use Wireshark display filters.
- How packet analysis supports Blue Team and SOC investigations.

## 11. Conclusion

Packet analysis is an important skill in cybersecurity. Wireshark helps security analysts understand network communication, investigate connection problems and identify unusual traffic.

Today I practised examining DNS and TCP traffic and learned how packet evidence supports network security investigations.

**Day 12 Completed – Packet Analysis with Wireshark**

#Cybersecurity #Wireshark #PacketAnalysis #Networking #BlueTeam #SOCAnalyst #LearningInPublic