
# Introduction to Nmap

## Overview
Nmap (Network Mapper) is an open-source network discovery and security auditing tool used to identify active hosts, discover open ports, detect running services, and gather information about network systems.

## Objectives
- Understand the fundamentals of Nmap.
- Learn basic Nmap scanning commands.
- Discover active hosts and open ports.
- Identify running services and their versions.
- Understand the role of Nmap in network reconnaissance.

## Key Features
- Host Discovery
- Port Scanning
- Service and Version Detection
- Operating System Detection
- Network Mapping
- Security Assessment

## Basic Nmap Commands

### 1. Check Nmap Version
```bash
nmap --version
```

### 2. Basic Network Scan
```bash
nmap <target-ip>
```

### 3. Scan Specific Ports
```bash
nmap -p 22,80,443 <target-ip>
```

### 4. Service Version Detection
```bash
nmap -sV <target-ip>
```

### 5. Operating System Detection
```bash
nmap -O <target-ip>
```

### 6. Scan All TCP Ports
```bash
nmap -p- <target-ip>
```

## Understanding Port States

| State | Meaning |
|---|---|
| Open | A service is accepting connections. |
| Closed | No service is listening on the port. |
| Filtered | A firewall or filter prevents Nmap from determining the state. |

## Practical Learning
Practised basic host discovery, port scanning, and service detection in an authorized lab environment.

## Importance in Cybersecurity
Nmap helps cybersecurity professionals identify exposed services, understand network configurations, and discover potential security risks.

## Safety Notice
Only scan systems and networks that you own or have explicit permission to assess.

## Resources
- https://nmap.org/
- https://nmap.org/book/man.html
- https://tryhackme.com/

## Learning Outcome

Developed a basic understanding of Nmap, its scanning capabilities, common commands, and its importance in network security and reconnaissance.
