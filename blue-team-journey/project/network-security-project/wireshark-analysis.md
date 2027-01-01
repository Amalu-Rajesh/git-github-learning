# Wireshark Network Traffic Analysis

## 1. Overview
This section focuses on using Wireshark to capture and analyse network traffic between a Kali Linux analysis machine and an authorised TryHackMe target.

The purpose is to understand how network communication takes place, identify relevant protocols, and observe HTTP traffic exchanged between the client and the target web server.

## 2. Objectives
- Understand packet capture using Wireshark.
- Identify the VPN network interface (`tun0`).
- Observe ICMP and TCP communication.
- Capture HTTP request and response packets.
- Examine packet details such as source IP, destination IP, ports, and protocols.
- Understand basic network traffic analysis techniques.

## 3. Lab Environment

| Component | Details |
|---|---|
| Analysis Machine | Kali Linux |
| Target Platform | TryHackMe |
| VPN Interface | tun0 |
| Target IP | 10.49.155.70 |
| Packet Analysis Tool | Wireshark |
| HTTP Testing Tool | cURL |

## 4. Activities Performed

### 4.1 VPN Interface Verification
Verified that the TryHackMe VPN interface was active using:

```bash
ip addr show tun0
```

### 4.2 Network Connectivity Test
Tested connectivity to the target:

```bash
ping -c 4 10.49.155.70
```

**Observation:** Four packets were transmitted and received successfully, with 0% packet loss.

### 4.3 HTTP Traffic Generation
Generated an HTTP request to the target web application:

```bash
curl -i http://10.49.155.70:8080/
```

**Observation:**
- HTTP response status: 200 OK
- Web server: Apache/2.4.58 (Ubuntu)
- Content type: text/html
- PHP session cookie was returned.

### 4.4 Wireshark Packet Capture
Attempted to capture network traffic using the `tun0` interface.

The interface was available, but packets were not successfully displayed during the capture attempts. Further troubleshooting is required.

## 5. Analysis Status

| Activity | Status |
|---|---|
| VPN verification | Completed |
| Target connectivity test | Completed |
| HTTP request generation | Completed |
| Wireshark capture | Pending |
| TCP packet analysis | Pending |
| HTTP packet inspection | Pending |
| Evidence screenshots | Pending |

## 6. Expected Analysis
Once packet capture is working, the following details will be examined:

- Source and destination IP addresses.
- TCP source and destination ports.
- TCP connection establishment.
- HTTP request and response details.
- Protocol information and packet sequence.

## 7. Conclusion
This exercise verified VPN connectivity and successful HTTP communication with the TryHackMe target. Wireshark capture troubleshooting remains in progress, so detailed packet analysis has not yet been completed.

## 8. Disclaimer
All testing is performed within an authorised TryHackMe training environment for educational purposes.