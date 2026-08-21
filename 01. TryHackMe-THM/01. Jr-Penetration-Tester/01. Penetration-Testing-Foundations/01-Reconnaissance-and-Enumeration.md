# 🔎 Reconnaissance and Enumeration

<p align="center">

<img src="https://img.shields.io/badge/TryHackMe-Guided%20Pentest%3A%20Web-red?style=for-the-badge">

<img src="https://img.shields.io/badge/Phase-Reconnaissance%20%26%20Enumeration-blue?style=for-the-badge">

<img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge">

</p>

---

# 📖 Executive Summary

Reconnaissance and Enumeration is the first phase of a penetration test where information is collected about the target before attempting any exploitation.

The objective of this phase was to identify:

- Network connectivity
- Exposed services
- Web technologies
- Public attack surface
- HTTP configuration
- Potential weaknesses
- Initial attack vectors

No exploitation was performed during this stage.

---

# 📑 Table of Contents

- Executive Summary
- STEP 1 — Lab Information
- STEP 2 — VPN Connectivity Verification
- STEP 3 — Network Connectivity
- STEP 4 — Port Scanning (Nmap)
- STEP 5 — HTTP Enumeration

Continue to:

- STEP 6 Directory Enumeration
- STEP 7 Application Mapping
- STEP 8 Developer Tools Analysis
- STEP 9 HTTP Security Header Analysis
- STEP 10 Cookie Analysis

---

# STEP 1 — Lab Information

---

## 🎯 Objective

Prepare the laboratory environment and identify the target machine before beginning reconnaissance.

---

## Lab Details

| Item | Value |
|------|-------|
| Platform | TryHackMe |
| Learning Path | Jr Penetration Tester |
| Module | Penetration Testing Foundations |
| Room | Guided Pentest: Web |
| Phase | Reconnaissance and Enumeration |
| Attacker OS | Kali Linux |
| Virtualization | VMware Workstation |
| VPN | TryHackMe OpenVPN (UDP) |
| Browser | Firefox |
| Target Application | RecruitX |
| Target IP | 10.82.170.88 |

---

## Methodology

Before beginning any penetration test:

- Verify VPN connectivity
- Verify routing
- Confirm target accessibility
- Begin enumeration

---

## Evidence

```
screenshots/01-lab-information.png
```

---

# STEP 2 — VPN Connectivity Verification

---

## 🎯 Objective

Verify that the attacking machine is successfully connected to the TryHackMe VPN.

---

## Tools Used

- OpenVPN
- ip
- ip route

---

## Verify Network Interfaces

Command

```bash
ip a
```

### Result

A VPN interface (**tun0**) was successfully created.

```
tun0
192.168.138.89/18
```

The physical interface remained:

```
eth0
192.168.202.130/24
```

---

## Verify Routing Table

Command

```bash
ip route
```

### Result

```
10.80.0.0/12 via tun0
```

Traffic destined for the TryHackMe laboratory network is routed through the VPN tunnel.

---

## Findings

✔ VPN connected successfully

✔ tun0 interface active

✔ Routing configured correctly

✔ Ready to communicate with the target machine

---

## Security Notes

A correctly configured VPN ensures that all penetration testing traffic remains within the isolated TryHackMe environment.

---

## Evidence

```
screenshots/02-ip-a.png

screenshots/03-ip-route.png
```

---

# STEP 3 — Network Connectivity

---

## 🎯 Objective

Verify that the target machine is reachable before beginning service enumeration.

---

## Tool Used

Ping

---

## Command

```bash
ping 10.82.170.88
```

---

## Result

```
4 packets transmitted

4 received

0% packet loss

Average latency

217 ms
```

---

## Findings

✔ Target is reachable

✔ ICMP allowed

✔ Stable latency

✔ Ready for active reconnaissance

---

## Security Notes

Successful ICMP responses indicate that the host is online and accessible through the VPN tunnel.

Although ICMP itself does not expose vulnerabilities, it confirms network reachability and is commonly used as the first connectivity check before active enumeration.

---

## Evidence

```
screenshots/04-ping.png
```

---

# STEP 4 — Port Scanning (Nmap)

---

## 🎯 Objective

Identify all exposed TCP services running on the target host.

---

## Tool Used

Nmap 7.98

---

## Command

```bash
nmap -sV -sC -p- 10.82.170.88
```

---

## Scan Options

| Option | Description |
|---------|-------------|
| -sV | Service Version Detection |
| -sC | Default NSE Scripts |
| -p- | Scan all TCP ports |

---

## Scan Results

| Port | Service | Version |
|------|----------|---------|
|22|SSH|OpenSSH 9.6p1|
|80|HTTP|Apache 2.4.58|
|3306|MySQL|Unauthorized|
|8080|HTTP|Apache Default Page|

---

## Important Findings

### SSH

```
OpenSSH 9.6
```

Remote administration service.

---

### HTTP

```
Apache 2.4.58
```

RecruitX web application.

---

### MySQL

```
3306/tcp

MySQL

Unauthorized
```

Database server is externally reachable.

---

### HTTP (8080)

Apache default installation page.

Potentially intended for development or administration.

---

## Security Findings

| Finding | Severity |
|----------|----------|
|Apache Version Disclosure|Low|
|MySQL Exposed|Medium|
|Apache Default Page|Low|

---

## Attack Surface

- SSH
- Apache
- MySQL
- RecruitX
- PHP

---

## Evidence

```
screenshots/05-nmap.png
```

---

# STEP 5 — HTTP Enumeration

---

## 🎯 Objective

Identify HTTP response headers, server technologies, and session management.

---

## Tool Used

curl

---

## Command

```bash
curl -I http://10.82.170.88
```

---

## Response Headers

```
HTTP/1.1 200 OK

Server: Apache/2.4.58

Set-Cookie: PHPSESSID

Content-Type: text/html
```

---

## Technology Fingerprinting

| Component | Result |
|------------|---------|
|Web Server|Apache 2.4.58|
|Backend|PHP|
|Session Cookie|PHPSESSID|
|Content Type|text/html|

---

## Findings

The HTTP response revealed:

- Apache version disclosure
- PHP session management
- PHP backend
- LAMP technology stack

---

## Security Impact

Version disclosure can help attackers identify known vulnerabilities associated with a specific software version.

Session cookies without additional security attributes should be reviewed during the next phase.

---

## Evidence

```
screenshots/06-http-header.png
```

---

➡ Continue to:

- STEP 6 Directory Enumeration
- STEP 7 Application Mapping
- STEP 8 Developer Tools Analysis
- STEP 9 HTTP Security Header Analysis
- STEP 10 Cookie Analysis

---

# STEP 6 — Directory Enumeration

---

## 🎯 Objective

Discover hidden files and directories that are not directly accessible through the application's navigation. Directory enumeration helps identify administrative panels, APIs, configuration files, upload locations, and other potentially sensitive resources.

---

## Tools Used

- Gobuster
- Firefox

---

## Command

```bash
gobuster dir \
-u http://10.82.170.88 \
-w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt \
-x php
```

---

## Methodology

A directory brute-force scan was performed using Gobuster against the web server.

The objective was to enumerate hidden resources that could increase the attack surface of the application.

---

## Directories Discovered

| Path | Description |
|------|-------------|
| /admin | Administrative interface |
| /api | Public API endpoint |
| /config | Configuration directory |
| /uploads | Upload directory |
| /includes | Application resources |
| /dashboard.php | User dashboard |
| /profile.php | User profile |
| /jobs.php | Job listings |
| /login.php | Login page |
| /register.php | User registration |
| /reset.php | Password reset |

---

## Manual Verification

Each discovered endpoint was manually verified using Firefox.

Additional observations include:

### /config

Directory listing enabled.

Exposed file:

```
db.php
```

---

### /uploads

Directory listing enabled.

```
documents/
```

---

### /uploads/documents

Directory accessible.

No uploaded files were present.

---

### /includes

Directory listing enabled.

Application resources were publicly accessible.

---

## Findings

✔ Multiple hidden application endpoints discovered

✔ Configuration directory exposed

✔ Upload directory exposed

✔ Public API discovered

✔ Authentication endpoints identified

---

## Security Impact

Directory enumeration significantly expands the visible attack surface.

Publicly accessible configuration directories and upload locations often become valuable targets during later exploitation phases.

---

## Risk Assessment

| Finding | Severity |
|---------|----------|
| Directory Listing Enabled | Medium |
| Configuration Directory Exposed | Medium |
| Upload Directory Accessible | Medium |
| Hidden Administrative Interface | Informational |

---

## Evidence

```
screenshots/07-gobuster.png

screenshots/08-config-directory.png

screenshots/09-uploads-directory.png

screenshots/10-uploads-documents.png

screenshots/11-includes-directory.png
```

---

# STEP 7 — Application Mapping

---

## 🎯 Objective

Understand the application's functionality and identify all user-accessible features before beginning exploitation.

---

## Tools Used

- Firefox

---

## Methodology

The application was explored manually by navigating every accessible page.

A standard user account was also created to observe authenticated functionality.

---

## Public Pages

- Home
- Login
- Register
- Jobs

---

## Authenticated Pages

After registration:

- Dashboard
- Profile
- Applications

---

## Password Recovery

Password reset functionality was identified.

```
/reset.php
```

---

## Application Version

Footer information revealed:

```
RecruitX v2.4
```

---

## Attack Surface Identified

- Authentication
- Registration
- Dashboard
- Profile
- Job Listings
- Password Reset
- API
- Upload Directory

---

## Findings

The application exposes multiple authenticated and unauthenticated features which will become targets during subsequent testing phases.

---

## Security Impact

Application mapping provides a complete understanding of available functionality and reduces the likelihood of overlooking potential attack vectors.

---

## Evidence

```
screenshots/12-homepage.png

screenshots/13-login.png

screenshots/14-register.png

screenshots/15-jobs.png

screenshots/16-dashboard.png

screenshots/17-profile.png

screenshots/18-reset-password.png
```

---

# STEP 8 — Developer Tools Analysis

---

## 🎯 Objective

Inspect client-side resources using browser Developer Tools to identify additional technologies, endpoints, and sensitive information.

---

## Tools Used

- Firefox Developer Tools

---

## Methodology

The browser's Developer Tools were used to inspect:

- Network Requests
- HTTP Responses
- HTML Source
- CSS Resources
- JavaScript Resources

---

## Network Analysis

Observed requests:

- jobs.php
- fonts.css
- bootstrap.min.css
- bootstrap.bundle.min.js

---

## Response Analysis

The HTTP response confirmed:

```
Apache/2.4.58
```

Content served as:

```
text/html
```

---

## HTML Source Review

The page source revealed:

- Bootstrap Framework
- Inter Font
- Bootstrap Icons
- Local CSS resources

---

## Technology Stack Identified

| Component | Result |
|-----------|---------|
| Apache | 2.4.58 |
| PHP | Yes |
| Bootstrap | Yes |
| Bootstrap Icons | Yes |
| Inter Font | Yes |

---

## Findings

Developer Tools revealed additional client-side technologies that were not immediately visible during manual browsing.

---

## Security Impact

Technology fingerprinting helps attackers identify known framework vulnerabilities and understand application architecture.

---

## Evidence

```
screenshots/19-network-tab.png

screenshots/20-response.png

screenshots/21-html-source.png
```

---

# STEP 9 — HTTP Security Header Analysis

---

## 🎯 Objective

Evaluate the application's HTTP response headers against common web security best practices.

---

## Methodology

Response headers were reviewed using:

- curl
- Browser Developer Tools

---

## Headers Observed

| Header | Present |
|---------|----------|
| Server | Yes |
| Content-Type | Yes |
| Cache-Control | Yes |
| Pragma | Yes |
| Expires | Yes |

---

## Missing Security Headers

The following recommended security headers were not observed:

- Strict-Transport-Security (HSTS)
- Content-Security-Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy

---

## Findings

The application exposes server information while omitting several recommended security headers.

---

## Security Impact

Missing security headers may increase exposure to attacks such as:

- Clickjacking
- MIME Sniffing
- Cross-Site Scripting (XSS)
- SSL Downgrade Attacks

Although not vulnerabilities by themselves, these missing headers reduce the application's overall defensive posture.

---

## Risk Assessment

| Finding | Severity |
|----------|----------|
| Missing Security Headers | Low |

---

## Evidence

```
screenshots/22-security-headers.png
```

---

# STEP 10 — Cookie Analysis

---

## 🎯 Objective

Analyze session cookies to identify security attributes and evaluate session management.

---

## Tools Used

- curl
- Firefox Developer Tools

---

## Session Cookie

```
PHPSESSID
```

---

## Cookie Attributes

| Attribute | Status |
|-----------|--------|
| Secure | ❌ Missing |
| HttpOnly | ❌ Missing |
| SameSite | Not Observed |

---

## Findings

The application uses PHP's default session management mechanism.

The session cookie lacks several recommended security attributes.

---

## Security Impact

Missing cookie attributes may increase exposure to:

- Session Hijacking
- Client-side Script Access
- Session Leakage over Unencrypted Connections

These issues should be validated further during authenticated testing.

---

## Risk Assessment

| Finding | Severity |
|----------|----------|
| Missing HttpOnly | Low |
| Missing Secure Flag | Low |
| Missing SameSite | Informational |

---

## Evidence

```
screenshots/23-cookie-analysis.png
```

---

# 📊 Reconnaissance Summary

| Category | Result |
|-----------|--------|
| Target IP | 10.82.170.88 |
| Operating System | Ubuntu Linux |
| Web Server | Apache 2.4.58 |
| Backend | PHP |
| Database | MySQL |
| Open Ports | 22, 80, 3306, 8080 |
| Public API | Yes |
| Directory Listing | Enabled |
| Configuration Directory | Exposed |
| Upload Directory | Accessible |
| Session Cookie | PHPSESSID |
| Missing Security Headers | Yes |
| Cookie Security Flags | Missing |
| Authentication | Login & Register |
| Password Reset | Available |
| Dashboard | Available |

---

# 🎯 Attack Surface Summary

The reconnaissance phase identified the following attack surface:

- SSH Service
- Apache HTTP Server
- RecruitX Web Application
- PHP Backend
- MySQL Service
- Login Page
- Registration Page
- Dashboard
- Profile Page
- Jobs Module
- Password Reset
- Public API
- Configuration Directory
- Upload Directory
- Directory Listing

These findings establish the foundation for the next phases of the penetration test.

---

# 📚 Lessons Learned

This phase demonstrated that a significant amount of valuable intelligence can be gathered without exploiting a single vulnerability.

The collected information includes:

- Network Services
- Technology Stack
- HTTP Configuration
- Directory Structure
- Authentication Features
- Public API Endpoints
- Client-side Technologies
- Cookie Configuration
- Security Header Configuration

This information will be leveraged during the exploitation phase to identify and validate vulnerabilities such as IDOR, authentication flaws, insecure direct object references, and remote code execution.

---

# ➡ Next Phase

The next phase of the engagement will focus on:

- IDOR Testing
- Authentication Testing
- Password Reset Analysis
- Authorization Testing
- Remote Code Execution
- Privilege Escalation
