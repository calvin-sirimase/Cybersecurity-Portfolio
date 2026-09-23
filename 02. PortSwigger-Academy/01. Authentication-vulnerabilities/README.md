# Authentication Vulnerabilities

PortSwigger Web Security Academy — Authentication Vulnerabilities

## Progress

- ✅ **10 labs solved**
- 🎯 Focus: understanding weaknesses in authentication mechanisms, session persistence, brute-force protections, password reset flows, and multi-factor authentication.

## Completed Labs

| # | Lab | Status |
|---|---|---|
| 01 | [Offline password cracking](./01.%20Offline%20password%20cracking.md) | ✅ Solved |
| 02 | [Brute-forcing a stay-logged-in cookie](./02.%20Brute-forcing%20a%20stay-logged-in%20cookie.md) | ✅ Solved |
| 03 | [Username Enumeration via Response Timing](./03.%20Username%20Enumeration%20via%20Response%20Timing.md) | ✅ Solved |
| 04 | [2FA Broken Logic](./04.%202FA%20Broken%20Logic.md) | ✅ Solved |
| 05 | [Broken brute-force protection, IP block](./05.%20Broken%20brute-force%20protection,%20IP%20block.md) | ✅ Solved |
| 06 | [Password reset poisoning via middleware](./06.%20Password%20reset%20poisoning%20via%20middleware.md) | ✅ Solved |
| 07 | [Username enumeration via subtly different responses](./07.%20Username%20enumeration%20via%20subtly%20different%20responses.md) | ✅ Solved |
| 08 | [Password brute-force via password change](./08.%20Password%20brute-force%20via%20password%20change.md) | ✅ Solved |
| 09 | [Password reset broken logic](./09.%20Password%20reset%20broken%20logic.md) | ✅ Solved |
| 10 | [Username Enumeration via Account Lock](./10.%20Username%20Enumeration%20via%20Account%20Lock.md) | ✅ Solved |

## Core Concepts Practiced

- Username enumeration
- Password brute-force
- Brute-force protection bypass
- Session and persistent authentication
- Cookie analysis
- Multi-factor authentication (2FA)
- Password reset vulnerabilities
- Password reset poisoning
- Authentication logic flaws
- Account lockout behavior
- Response timing analysis

## Techniques / Tools

- Burp Suite Proxy
- Burp Suite Repeater
- Burp Suite Intruder
- HTTP request/response analysis
- Parameter manipulation
- Cookie manipulation
- Response comparison
- Timing analysis
- Credential attack testing
- Authentication flow analysis

## Pentesting Mindset

When assessing authentication, do not only test whether a valid username/password works. Analyze the entire authentication lifecycle:

```text
Login
  ↓
Username handling
  ↓
Password validation
  ↓
Brute-force protection
  ↓
2FA / MFA
  ↓
Session creation
  ↓
Persistent login
  ↓
Password reset
  ↓
Account recovery
  ↓
Logout / session invalidation
```

The objective is to identify differences in application behavior that allow an attacker to bypass, weaken, or abuse the intended authentication controls.

## Status

**Completed ✅**

## Next Learning Area

**CSRF → SQL Injection → XSS → File Upload → XXE → SSRF → Business Logic → API Security**

Authentication remains a core testing area and should be revisited when new application attack surfaces or chaining opportunities are encountered.
