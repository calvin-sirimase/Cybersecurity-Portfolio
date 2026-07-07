# Reconnaissance and Enumeration

## Objective

The objective of this phase is to identify exposed services, technologies, directories, and application functionality before attempting exploitation.

---

## Target Information

| Item | Value |
|------|-------|
| Target | RecruitX |
| IP Address | 10.82.148.177 |
| Web Port | 80 |
| Scan Date | July 2026 |

---

# Port Scanning

Command:

```bash
nmap -sV -sC -p- 10.82.148.177
```

Result:

| Port | Service | Version |
|------|---------|---------|
|22|SSH|OpenSSH 9.6p1|
|80|Apache|2.4.58|
|3306|MySQL|Unauthorized|
|8080|Apache Default Page|

---

# HTTP Header Enumeration

Command

```bash
curl -I http://10.82.148.177
```

Interesting Findings

- Apache 2.4.58
- PHPSESSID Cookie
- PHP Application
- LAMP Stack

---

# Directory Enumeration

Command

```bash
gobuster dir -u http://10.82.148.177 \
-w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt \
-x php
```

Interesting directories discovered

- /admin
- /uploads
- /config
- /includes
- /api

---

# API Enumeration

Discovered endpoint

```

/api/user
/api/jobs
/api/applications

```

---

# Findings

- Apache 2.4.58
- PHP Application
- MySQL Backend
- Hidden API
- Upload Directory
- Admin Panel
- Password Reset Page

---

# Lessons Learned

During reconnaissance, several hidden resources were identified through directory enumeration. These findings will be used in later stages of the engagement, particularly for IDOR, password reset abuse, and privilege escalation.
