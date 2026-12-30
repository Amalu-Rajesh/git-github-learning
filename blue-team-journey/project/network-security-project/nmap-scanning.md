# Network Discovery and Nmap Scanning

## Objective
To identify the available TCP ports and running network services on the authorised TryHackMe target machine.

## Tool Used
- Nmap 7.98
- Kali Linux

## Command Executed

```bash
nmap -sV -oA network-assessment 10.48.134.93
```

## Results

| Port | State | Service | Version |
|---|---|---|---|
| 21/tcp | Open | FTP | vsftpd 3.0.5 |
| 22/tcp | Open | SSH | OpenSSH 9.6p1 |
| 80/tcp | Open | HTTP | WebSockify Python/3.12.3 |
| 5901/tcp | Open | VNC | Protocol 3.8 |
| 8080/tcp | Open | HTTP | Apache 2.4.58 |

## Observations

- The target host was reachable.
- Five open TCP ports were identified.
- Multiple network services were detected.
- The HTTP service on port 80 returned error responses to Nmap probes.
- Further investigation is required to understand service configurations and potential security risks.

## Output Files

The scan results were saved in three formats:

- network-assessment.nmap
- network-assessment.xml
- network-assessment.gnmap

## Conclusion

The Nmap assessment successfully identified five open TCP ports and their associated services. These findings provide an initial understanding of the target's network exposure and establish a starting point for further security investigation.

No confirmed vulnerabilities were established through this scan alone.