# Day 7 – DNS and DHCP

## 1. What is DNS?

DNS stands for Domain Name System.

DNS translates human-readable domain names into IP addresses.

Example:

When we enter `google.com` in a browser, DNS helps find the corresponding IP address.

### How DNS works

1. User enters a domain name.
2. Browser checks its DNS cache.
3. A DNS resolver searches for the IP address if needed.
4. The IP address is returned.
5. Browser connects to the destination server.

### Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps domain to IPv4 address |
| AAAA | Maps domain to IPv6 address |
| CNAME | Creates an alias for another domain |
| MX | Specifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text information |

DNS commonly uses port 53 (UDP and TCP).

## 2. What is DHCP?

DHCP stands for Dynamic Host Configuration Protocol.

DHCP automatically assigns IP configuration to devices on a network.

It provides:
- IP address
- Subnet mask
- Default gateway
- DNS server address

DHCP commonly uses:
- UDP port 67 – Server
- UDP port 68 – Client

## 3. How DHCP works (DORA Process)

DORA represents four steps:

1. Discover – Client searches for a DHCP server.
2. Offer – Server offers an IP address.
3. Request – Client requests the offered address.
4. Acknowledge – Server confirms the assignment.

## 4. DNS vs DHCP

| DNS | DHCP |
|---|---|
| Resolves domain names | Assigns IP configuration |
| Helps locate servers | Helps devices join networks |
| Port 53 | UDP ports 67 and 68 |
| Uses DNS records | Uses DORA process |

## 5. Why are DNS and DHCP important in cybersecurity?

- DNS monitoring helps identify suspicious domain lookups.
- DNS logs can help detect malicious domains.
- Unusual DNS traffic may indicate malware or data exfiltration.
- Rogue DHCP servers can provide incorrect network settings.
- DHCP logs can help identify devices on a network.

## 6. Practical Commands

### Windows

Check IP configuration:

```cmd
ipconfig /all
```

Display DNS cache:

```cmd
ipconfig /displaydns
```

Clear DNS cache:

```cmd
ipconfig /flushdns
```

Find a domain's IP address:

```cmd
nslookup google.com
```

### Linux

Check IP addresses:

```bash
ip addr
```

Find a domain's IP address:

```bash
nslookup google.com
```

## 7. Day 7 Summary

Today I learned about DNS, DHCP, DNS record types, the DHCP DORA process, common ports and their importance in cybersecurity.

**Learning Path:** Cybersecurity – Blue Team / SOC Analyst