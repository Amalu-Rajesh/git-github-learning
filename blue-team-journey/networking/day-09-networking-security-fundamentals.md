
# Day 09 - Network Security Fundamentals

## 1. What is Network Security?

Network security refers to the practices, technologies and policies used to protect computer networks from unauthorized access, misuse, attacks and data theft.

Its main purpose is to ensure the confidentiality, integrity and availability of network resources.

## 2. Objectives of Network Security

Network security follows the CIA Triad.

### 1. Confidentiality
Ensures that information is accessible only to authorized users.

Example: Encryption protects sensitive data.

### 2. Integrity
Ensures that data is not modified or altered without authorization.

Example: Hashing helps verify data integrity.

### 3. Availability
Ensures that network resources and services remain accessible when needed.

Example: Backup systems and DDoS protection.

## 3. What is a Firewall?

A firewall is a network security device or software that monitors and controls incoming and outgoing network traffic based on predefined security rules.

Functions:
- Blocks unauthorized traffic.
- Allows legitimate traffic.
- Filters network packets.
- Helps prevent unauthorized access.

Types of Firewalls:
1. Packet Filtering Firewall
2. Stateful Inspection Firewall
3. Proxy Firewall
4. Next-Generation Firewall (NGFW)

## 4. What is IDS?

IDS stands for Intrusion Detection System.

It monitors network traffic or system activities to identify suspicious behavior and potential security threats.

Functions:
- Detects suspicious activities.
- Identifies possible attacks.
- Generates security alerts.
- Helps security teams investigate incidents.

Types:
1. NIDS - Network-based Intrusion Detection System.
2. HIDS - Host-based Intrusion Detection System.

An IDS primarily detects and alerts.

## 5. What is IPS?

IPS stands for Intrusion Prevention System.

It monitors network traffic and can automatically detect and block malicious activities.

Functions:
- Monitors network traffic.
- Detects malicious behavior.
- Blocks suspicious connections.
- Prevents known attacks.

Types:
1. Network-based IPS (NIPS).
2. Host-based IPS (HIPS).

An IPS can actively prevent threats.

## 6. Difference Between IDS and IPS

| IDS | IPS |
|---|---|
| Intrusion Detection System | Intrusion Prevention System |
| Detects threats | Detects and prevents threats |
| Generates alerts | Can block malicious traffic |
| Usually monitors traffic passively | Usually operates inline |
| Helps investigate attacks | Helps stop attacks |

## 7. What is VPN?

VPN stands for Virtual Private Network.

A VPN creates an encrypted connection over an existing network, such as the internet, to protect data in transit and provide secure remote access.

Uses:
- Protects data during transmission.
- Supports secure remote access.
- Helps protect communication over untrusted networks.
- Connects remote offices securely.

Common VPN protocols:
- IPsec
- OpenVPN
- WireGuard
- IKEv2

## 8. What is Network Segmentation?

Network segmentation is the process of dividing a large network into smaller, separate sections.

Benefits:
- Limits unauthorized access.
- Reduces attack surfaces.
- Controls network traffic.
- Helps contain security incidents.
- Improves network management.

Example:
An organization can separate its employee network, guest Wi-Fi and server network.

## 9. What is Encryption?

Encryption is the process of converting readable data (plaintext) into unreadable data (ciphertext) using an encryption algorithm and key.

Types:

### Symmetric Encryption
Uses the same secret key for encryption and decryption.

Example: AES.

### Asymmetric Encryption
Uses a public key and a private key.

Examples: RSA and Elliptic Curve Cryptography (ECC).

## 10. What is Authentication?

Authentication is the process of verifying the identity of a user or device before granting access.

Examples:
- Password authentication.
- Multi-Factor Authentication (MFA).
- Biometric authentication.
- Certificate-based authentication.

## 11. What is Authorization?

Authorization determines what an authenticated user is allowed to access or perform.

Example:
An employee may access company files but cannot modify administrator settings.

## 12. What is Access Control?

Access control is a security mechanism that determines who can access network resources and what actions they can perform.

Common models:

1. DAC - Discretionary Access Control.
2. MAC - Mandatory Access Control.
3. RBAC - Role-Based Access Control.
4. ABAC - Attribute-Based Access Control.

## 13. What is Zero Trust Security?

Zero Trust is a security model based on the principle of "Never Trust, Always Verify."

It assumes that no user or device should automatically be trusted, even if it is inside the organization's network.

Principles:
- Verify every access request.
- Use least-privilege access.
- Continuously monitor activities.
- Authenticate users and devices.
- Limit unnecessary access.

## 14. Common Network Security Threats

1. DoS Attack: Attempts to make a service unavailable.
2. DDoS Attack: Uses multiple systems to overwhelm a target.
3. Man-in-the-Middle Attack: Intercepts communication between parties.
4. IP Spoofing: Uses a forged source IP address.
5. Port Scanning: Identifies open ports and network services.
6. Packet Sniffing: Captures and analyzes network traffic.
7. Malware: Malicious software that can damage systems or steal information.
8. Phishing: Tricks users into revealing sensitive information.

## 15. Role of a SOC Analyst in Network Security

A SOC Analyst monitors networks and systems to identify, investigate and respond to security threats.

Responsibilities:
- Monitor firewall logs.
- Analyze IDS/IPS alerts.
- Investigate suspicious IP addresses.
- Identify unusual network traffic.
- Detect unauthorized access.
- Investigate potential attacks.
- Escalate security incidents.
- Document security findings.

## 16. Key Takeaways

- Network security protects networks and data.
- CIA Triad represents Confidentiality, Integrity and Availability.
- Firewalls filter network traffic.
- IDS detects suspicious activities.
- IPS detects and blocks malicious traffic.
- VPN provides encrypted communication.
- Network segmentation separates network resources.
- Encryption protects sensitive information.
- Authentication verifies identity.
- Authorization determines access permissions.
- Zero Trust follows Never Trust, Always Verify.
