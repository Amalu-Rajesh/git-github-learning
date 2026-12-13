# Day 11 – HTTP, HTTPS, SSH and FTP

## 1. Introduction
Application layer protocols allow devices to communicate and exchange information over a network.

## 2. HTTP (Hypertext Transfer Protocol)
- Used to transfer web pages between a web server and a browser.
- Uses port 80.
- Data is transmitted without encryption.
- Vulnerable to interception.

## 3. HTTPS (Hypertext Transfer Protocol Secure)
- Secure version of HTTP.
- Uses TLS encryption to protect communication.
- Uses port 443.
- Protects sensitive information such as passwords and payment details.

## 4. SSH (Secure Shell)
- Used to securely access and manage remote computers.
- Provides encrypted communication.
- Uses port 22.
- Commonly used by system administrators.

## 5. FTP (File Transfer Protocol)
- Used to transfer files between computers.
- Uses port 21 for control connections.
- Traditional FTP does not encrypt data.
- SFTP is a secure alternative that operates over SSH.

## 6. Important Ports

| Protocol | Port |
|---|---|
| HTTP | 80 |
| HTTPS | 443 |
| SSH | 22 |
| FTP | 21 |

## 7. Cybersecurity Importance
- HTTP traffic can expose sensitive information.
- HTTPS protects data through encryption.
- SSH helps administrators securely manage servers.
- FTP can expose credentials and files if not secured.
- Attackers may exploit insecure protocols to steal information.

## 8. Practical Activities
- Visit HTTP and HTTPS websites.
- Identify secure connections in a browser.
- Connect to a Linux machine using SSH.
- Explore FTP and SFTP differences.
- Observe HTTP and HTTPS traffic using Wireshark.

## 9. Key Takeaways
Understanding these protocols helps security analysts monitor network communication, identify insecure services and detect suspicious activities.