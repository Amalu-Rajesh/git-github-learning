# Day 14 – TCP Handshake and DNS Packet Investigation

## 1. Introduction

Today I practised investigating TCP connections and DNS communication using Wireshark.

The goal was to understand how devices establish TCP connections, how DNS queries and responses work, and how packet evidence helps Blue Team analysts investigate network activity.

## 2. TCP Three-Way Handshake

TCP uses a three-way handshake to establish a connection between a client and a server.

### Three Steps

1. **SYN:** Client requests a connection.
2. **SYN-ACK:** Server acknowledges the request.
3. **ACK:** Client confirms the connection.

### Connection Flow

```text
Client                  Server
  |                        |
  |-------- SYN ---------->|
  |                        |
  |<----- SYN-ACK ----------|
  |                        |
  |-------- ACK ---------->|
  |                        |
  |   Connection Ready     |
```

## 3. Useful TCP Display Filters

| Wireshark Filter | Purpose |
|---|---|
| `tcp` | Display TCP packets |
| `tcp.flags.syn == 1` | Find SYN packets |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Find initial SYN requests |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | Find SYN-ACK responses |
| `tcp.flags.reset == 1` | Find TCP reset packets |
| `tcp.analysis.retransmission` | Find TCP retransmissions |

## 4. TCP Investigation Method

1. Open Wireshark.
2. Start a capture on your authorised network interface.
3. Generate normal network traffic.
4. Apply the initial SYN filter:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

5. Identify the client and server IP addresses.
6. Record the source and destination ports.
7. Find the matching SYN-ACK response.
8. Identify the final ACK packet.
9. Compare timestamps and sequence numbers.
10. Record your observations.

## 5. DNS Packet Investigation

DNS (Domain Name System) translates domain names into IP addresses.

For example, when a user visits a website, the device may send a DNS query to find the website's IP address.

### DNS Query and Response

```text
Client                  DNS Server
  |                         |
  |------ DNS Query ------->|
  |                         |
  |<----- DNS Response -----|
  |                         |
```

### Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| CNAME | Provides an alias for another domain |
| MX | Identifies mail servers |

## 6. Useful DNS Display Filters

| Wireshark Filter | Purpose |
|---|---|
| `dns` | Display DNS packets |
| `dns.flags.response == 0` | DNS queries |
| `dns.flags.response == 1` | DNS responses |
| `dns.qry.type == 1` | A-record queries |
| `dns.qry.type == 28` | AAAA-record queries |

## 7. DNS Investigation Method

1. Start a Wireshark capture.
2. Generate DNS activity using a normal domain lookup.
3. Apply the filter:

```text
dns
```

4. Identify a DNS query.
5. Record the queried domain.
6. Identify the query type (A or AAAA).
7. Find the matching DNS response.
8. Compare transaction IDs.
9. Check the response code and returned answer.
10. Compare query and response timestamps.

## 8. Common DNS Response Codes

| Response Code | Meaning |
|---|---|
| NOERROR | Query completed successfully |
| NXDOMAIN | Requested domain does not exist |
| SERVFAIL | DNS server failed to complete the query |
| REFUSED | DNS server refused the query |

## 9. Common Investigation Observations

| Observation | Possible Explanation |
|---|---|
| TCP handshake completed | Connection was established in the capture |
| SYN without SYN-ACK | Reply may be missing, filtered or delayed |
| Repeated SYN packets | Possible unanswered connection attempts |
| TCP retransmissions | Possible packet loss or delay |
| DNS query without response | Missing response, capture gap or resolver issue |
| NXDOMAIN response | Requested domain does not exist |
| TLS application data unreadable | Communication is encrypted |

**Important:** A single unusual packet does not prove malicious activity. Always examine surrounding traffic and additional evidence.

## 10. Investigation Worksheet

### TCP Handshake

| Field | Observation |
|---|---|
| Client IP and source port | |
| Server IP and destination port | |
| TCP stream number | |
| SYN packet | |
| SYN-ACK packet | |
| ACK packet | |
| Handshake complete? | |
| Additional observations | |

### DNS Investigation

| Field | Observation |
|---|---|
| Domain queried | |
| Query type | |
| DNS resolver IP | |
| Transaction ID | |
| Response code | |
| Returned answer | |
| Query-to-response time | |
| Additional observations | |

## 11. Practical Investigation Tasks

- [ ] Identify one complete TCP three-way handshake.
- [ ] Identify the SYN, SYN-ACK and ACK packets.
- [ ] Find one DNS A-record query and response.
- [ ] Find an AAAA query if available.
- [ ] Compare DNS query and response timestamps.
- [ ] Identify the DNS response code.
- [ ] Record packet observations.
- [ ] Write a short investigation conclusion.

## 12. Evidence and Safety

- Capture traffic only on your own device or an authorised network.
- Do not inspect other people's private traffic.
- Do not upload unredacted packet captures containing sensitive information.
- Remove private IP addresses, MAC addresses, hostnames and personal details from public screenshots.
- Record actual observations instead of assuming what happened.

## 13. What I Learned

- How the TCP three-way handshake works.
- How to identify TCP flags in Wireshark.
- How to investigate DNS queries and responses.
- How to identify DNS record types.
- How to inspect transaction IDs and response codes.
- How to recognise retransmissions and incomplete connections.
- How packet evidence supports SOC investigations.

## 14. Conclusion

TCP handshake and DNS packet investigation are important skills for network security monitoring.

Through Wireshark, I learned how to inspect connection establishment, analyse DNS communication and document packet-level evidence.

These skills help build a strong foundation for Blue Team operations and SOC Analyst investigations.

**Day 14 – TCP Handshake and DNS Packet Investigation**

#Cybersecurity #Wireshark #TCPHandshake #DNS #PacketAnalysis #BlueTeam #SOCAnalyst #LearningInPublic