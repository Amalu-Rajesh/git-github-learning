
# Day 10 - Network Troubleshooting and Diagnostics

## 1. What is Network Troubleshooting?

Network troubleshooting is the process of identifying, diagnosing and resolving problems that affect network connectivity and performance.

Its main purpose is to ensure that network devices and services communicate properly.

## 2. Common Network Problems

1. No Internet Connection
2. Slow Network Speed
3. DNS Resolution Failure
4. IP Address Conflict
5. Incorrect Default Gateway
6. Packet Loss
7. High Network Latency
8. Firewall Blocking Connections
9. Wi-Fi Connectivity Issues
10. Network Hardware Failure

## 3. What is Network Diagnostics?

Network diagnostics is the process of examining network devices, connections and configurations to identify faults and performance issues.

It involves using diagnostic tools and commands to investigate network problems.

## 4. Important Network Troubleshooting Commands

### 1. ipconfig

Used in Windows to view and manage IP configuration.

Command:

ipconfig

Displays:
- IPv4 address
- Subnet mask
- Default gateway

Additional commands:

ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /flushdns

### 2. ping

Used to test connectivity between two devices over an IP network.

Command:

ping google.com

Uses ICMP Echo Request and Echo Reply messages.

Helps identify:
- Network connectivity
- Packet loss
- Response time

### 3. tracert

Used in Windows to identify the route taken by packets to reach a destination.

Command:

tracert google.com

Helps identify network delays and possible routing problems.

### 4. traceroute

Used in Linux to trace the path taken by packets to reach a destination.

Command:

traceroute google.com

### 5. nslookup

Used to query DNS servers and obtain domain name information.

Command:

nslookup google.com

Helps troubleshoot DNS resolution problems.

### 6. netstat

Used to display active network connections, listening ports and network statistics.

Command:

netstat -ano

Displays:
- Protocol
- Local address
- Foreign address
- Connection state
- Process ID (PID)

### 7. arp

Used to display and manage the ARP cache.

Command:

arp -a

Displays IP addresses and their corresponding MAC addresses.

### 8. route

Used to view and manage the IP routing table.

Windows command:

route print

Linux command:

ip route

### 9. hostname

Used to display the name of the current computer.

Command:

hostname

### 10. pathping

Used in Windows to examine the route to a destination and identify packet loss and network latency.

Command:

pathping google.com

## 5. Important Linux Networking Commands

### 1. ip addr

Displays IP addresses assigned to network interfaces.

Command:

ip addr

### 2. ip route

Displays the routing table.

Command:

ip route

### 3. ping

Tests network connectivity.

Command:

ping google.com

### 4. ss

Displays socket information and network connections.

Command:

ss -tuln

### 5. dig

Queries DNS servers for domain information.

Command:

dig google.com

### 6. traceroute

Displays the route taken by packets.

Command:

traceroute google.com

### 7. hostname -I

Displays the IP addresses assigned to the system.

Command:

hostname -I

## 6. What is Packet Loss?

Packet loss occurs when data packets fail to reach their intended destination.

Causes:
- Network congestion
- Faulty hardware
- Wireless interference
- Incorrect network configuration
- Routing problems

## 7. What is Latency?

Latency is the time taken for data to travel from its source to its destination.

It is usually measured in milliseconds (ms).

High latency can cause:
- Slow communication
- Video call delays
- Online gaming lag
- Poor application performance

## 8. What is DNS Troubleshooting?

DNS troubleshooting involves identifying problems that prevent domain names from being translated into IP addresses.

Common DNS issues:
- DNS server unavailable.
- Incorrect DNS configuration.
- DNS resolution failure.
- Incorrect DNS records.

Useful commands:

nslookup google.com
ipconfig /flushdns

## 9. Basic Network Troubleshooting Methodology

Step 1: Identify the problem.

Step 2: Gather information about the network.

Step 3: Check physical and wireless connections.

Step 4: Verify IP configuration.

Step 5: Test connectivity using ping.

Step 6: Check DNS resolution using nslookup.

Step 7: Trace the network route using tracert.

Step 8: Examine active connections and network services.

Step 9: Apply the appropriate solution.

Step 10: Verify that the problem is resolved and document the findings.

## 10. Common Network Troubleshooting Tools

1. Wireshark - Captures and analyzes network packets.
2. Ping - Tests network connectivity.
3. Traceroute - Identifies the network path.
4. Nslookup - Troubleshoots DNS.
5. Netstat - Examines network connections.
6. Nmap - Discovers hosts and services on authorized networks.
7. TCPView - Displays TCP and UDP connections in Windows.

## 11. Role of a SOC Analyst in Network Diagnostics

A SOC Analyst uses network diagnostic techniques to investigate suspicious activities and connectivity issues.

Responsibilities:
- Analyze network traffic.
- Investigate unusual connections.
- Identify suspicious IP addresses.
- Monitor network ports.
- Investigate DNS-related alerts.
- Examine packet loss and unusual traffic patterns.
- Identify possible network attacks.
- Document investigation results.

## 12. Key Takeaways

- Network troubleshooting identifies and resolves network problems.
- ipconfig displays Windows IP configuration.
- ping tests network connectivity.
- tracert identifies the network path.
- nslookup investigates DNS resolution.
- netstat displays network connections.
- arp displays IP-to-MAC mappings.
- route print displays the Windows routing table.
- Wireshark analyzes network packets.
- Network diagnostics are important for SOC Analysts.
