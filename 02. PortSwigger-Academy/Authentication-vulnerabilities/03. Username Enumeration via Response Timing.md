# Lab: Username Enumeration via Response Timing

**Platform:** PortSwigger Web Security Academy

**Category:** Authentication Vulnerabilities

**Difficulty:** Practitioner

**Status:** ✅ Solved

---

# Objective

Identify a valid username by analysing HTTP response timing, then brute-force the corresponding password to gain access to the target account.

---

# Skills Learned

- Username Enumeration
- Response Timing Analysis
- Burp Repeater
- Burp Intruder
- Pitchfork Attack
- HTTP Header Manipulation
- X-Forwarded-For Header
- Brute Force Authentication
- HTTP Status Code Analysis

---

# Vulnerability Overview

Some authentication mechanisms unintentionally reveal whether a username exists.

Although the application always returns the same error message:

```
Invalid username or password.
```

the server processes **valid usernames** differently from **invalid usernames**.

This causes a measurable difference in response time.

By observing these timing differences, an attacker can identify valid usernames without receiving any explicit confirmation.

The application also implements IP-based brute-force protection, but this can be bypassed by spoofing the client IP using the `X-Forwarded-For` header.

---

# Lab Workflow

## Step 1 — Capture Login Request

Intercept an invalid login request using Burp Suite Proxy.

Example request:

```
POST /login HTTP/2

username=test
password=test
```

Send the request to Burp Repeater.

---

## Step 2 — Identify IP Rate Limiting

Multiple failed login attempts trigger brute-force protection.

To bypass this protection, add the following HTTP header:

```
X-Forwarded-For: 1
```

This header will later become a payload position inside Burp Intruder.

---

## Step 3 — Discover Valid Username

Configure Burp Intruder.

Attack type:

```
Pitchfork
```

Payload Position 1

```
X-Forwarded-For
```

Payload Type

```
Numbers
```

Range

```
1 - 100
```

Payload Position 2

```
username
```

Payload Type

```
Simple List
```

Use the supplied username wordlist.

Keep the password fixed as a very long string (approximately 100 characters).

Example:

```
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
```

---

## Step 4 — Analyse Response Timing

Start the attack.

Observe the following columns:

- Response received
- Response completed

One username consistently responds noticeably slower than the others.

Valid username identified:

```
oracle
```

---

## Step 5 — Brute Force Password

Create another Intruder attack.

Keep the username fixed.

```
username=oracle
```

Use Pitchfork again.

Payload Position 1

```
X-Forwarded-For
```

Numbers

```
1 - 100
```

Payload Position 2

```
password
```

Use the supplied password wordlist.

---

## Step 6 — Identify Successful Login

Start the attack.

Observe the HTTP Status Code.

Most responses:

```
200 OK
```

Successful authentication:

```
302 Found
```

Password discovered:

```
nicole
```

---

## Step 7 — Login

Credentials:

```
Username : oracle
Password : nicole
```

Successfully accessed:

```
/my-account
```

Lab solved.

---

# Root Cause

The application performs additional password verification only after a valid username is found.

As a result:

- Invalid usernames fail immediately.
- Valid usernames require additional processing.

This timing difference leaks information about existing accounts.

Furthermore, the application trusts the `X-Forwarded-For` header for client identification, allowing attackers to bypass IP-based rate limiting.

---

# Security Impact

An attacker can:

- Enumerate valid usernames
- Bypass IP-based brute-force protection
- Perform targeted password attacks
- Reduce brute-force complexity
- Increase the success rate of account compromise

---

# Mitigation

Developers should:

- Return identical responses for all login failures.
- Ensure response times remain constant regardless of username validity.
- Avoid trusting client-controlled headers such as `X-Forwarded-For`.
- Implement server-side rate limiting.
- Introduce account lockout mechanisms.
- Deploy CAPTCHA after repeated failures.
- Enable Multi-Factor Authentication (MFA).

---

# Tools Used

- Burp Suite Professional
- Burp Proxy
- Burp Repeater
- Burp Intruder
- Chromium Browser

---

# Key Takeaways

This lab demonstrates that authentication weaknesses are not always visible through response messages.

Even when an application displays identical error messages, subtle differences in processing time may still disclose sensitive information.

It also highlights why client-controlled headers such as `X-Forwarded-For` should never be trusted for implementing security controls.

---

# References

PortSwigger Web Security Academy

Authentication Vulnerabilities

Username Enumeration via Response Timing

https://portswigger.net/web-security/authentication
