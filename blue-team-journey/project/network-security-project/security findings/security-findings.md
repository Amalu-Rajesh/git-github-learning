# Security Findings and Recommendations

## 1. Overview

This document summarises the security observations identified during the Basic Network Security Assessment and Monitoring project.

The assessment was conducted in an authorised TryHackMe lab using Kali Linux and basic network and web application testing tools.

## 2. Identified Findings

### Finding 1: Exposed Network Services

**Tool:** Nmap

**Observation:**
The initial network scan identified multiple open TCP ports and services, including:

- Port 21 – FTP
- Port 22 – SSH
- Port 80 – HTTP
- Port 5901 – VNC
- Port 8080 – HTTP (Apache)

**Potential Risk:**
Unnecessary or improperly secured services can increase the attack surface of a system.

**Recommendation:**
- Disable services that are not required.
- Restrict access to administrative services.
- Apply security updates.
- Monitor exposed services regularly.

### Finding 2: Reflected Cross-Site Scripting (XSS)

**Tool:** cURL and Web Browser

**Observation:**
The AtlasNews search functionality reflected user-controlled input without appropriate output encoding. A JavaScript test payload executed in the browser.

**Potential Risk:**
An attacker could potentially execute malicious scripts in another user's browser through a crafted link.

**Recommendation:**
- Apply context-aware output encoding.
- Validate user input.
- Implement an appropriate Content Security Policy.
- Avoid inserting untrusted input directly into HTML.

### Finding 3: Stored Cross-Site Scripting (XSS)

**Tool:** Web Browser

**Observation:**
The Guestbook functionality rendered submitted HTML content. A JavaScript test payload executed when the submitted content was displayed.

**Potential Risk:**
If stored content is displayed to other users, malicious scripts could execute in their browsers under the application's origin.

**Recommendation:**
- Encode untrusted content before displaying it.
- Sanitise HTML if HTML input is genuinely required.
- Apply a suitable Content Security Policy.
- Restrict access to sensitive application functions.

**Note:** The application indicated that guestbook messages were stored in session memory. Cross-session persistence was not verified.

## 3. Security Improvement Plan

| Area | Recommended Action |
|---|---|
| Network security | Restrict unnecessary open ports |
| FTP | Review whether the service is required and securely configured |
| SSH | Use strong authentication and restrict access |
| VNC | Restrict remote desktop access |
| Web application | Implement output encoding |
| Input handling | Validate and safely process user input |
| Monitoring | Capture and review network traffic |

## 4. Monitoring and Further Investigation

The following activities remain planned:

- Complete Wireshark packet capture.
- Inspect TCP connection establishment.
- Examine HTTP request and response packets.
- Save packet capture evidence.
- Review the overall assessment results.

## 5. Conclusion

The assessment identified exposed network services and two web application security weaknesses: reflected XSS and stored XSS.

The findings demonstrate the importance of secure input handling, proper output encoding, limiting unnecessary network exposure, and monitoring network communication.

## 6. Disclaimer

All testing was performed in an authorised TryHackMe training environment for educational purposes. No unauthorised systems were targeted.