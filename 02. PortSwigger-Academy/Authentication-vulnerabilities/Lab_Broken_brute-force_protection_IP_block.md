# Lab: Broken brute-force protection, IP block

**Platform:** PortSwigger Web Security Academy

**Category:** Authentication Vulnerabilities

**Difficulty:** Practitioner

**Status:** ✅ Solved

---

# Objective

Exploit a logic flaw in the application's brute-force protection mechanism to discover the victim's password and access their account.

Victim:

```

Username: carlos

```

Attacker Account:

```

Username: wiener
Password: peter

```

---

# Lab Description

The application temporarily blocks an IP address after three consecutive failed login attempts.

However, the failed-attempt counter is reset whenever a successful login occurs.

This creates a logic flaw that allows an attacker to continuously brute-force another user's password by periodically authenticating with a valid account.

---

# Vulnerability

Broken Authentication

Improper Brute-force Protection

Business Logic Flaw

CWE-307 Improper Restriction of Excessive Authentication Attempts

---

# Tools Used

- Burp Suite Professional
- Burp Intruder
- Resource Pool
- Chromium Browser

---

# Attack Overview

Normal implementation:

```

Fail
Fail
Fail

↓

IP Blocked

```

Application logic flaw:

```

Carlos -> Wrong
Carlos -> Wrong

Wiener -> Correct

↓

Counter Reset

Carlos -> Wrong
Carlos -> Wrong

Wiener -> Correct

↓

Counter Reset

Repeat...

```

This completely bypasses the intended brute-force protection.

---

# Step 1 — Login

Login using the provided credentials.

```

Username : wiener
Password : peter

```

Intercept the login request using Burp Proxy.

Send the request to Burp Intruder.

---

# Step 2 — Configure Intruder

Attack type:

```

Pitchfork

```

Payload positions:

```

username=
password=

```

---

# Step 3 — Configure Resource Pool

Create a new Resource Pool.

```

Maximum Concurrent Requests = 1

```

Reason:

The application resets the failed-login counter only when requests are processed sequentially.

Sending multiple concurrent requests may cause the successful login request to arrive too late, resulting in the IP being blocked.

---

# Step 4 — Prepare Username Payload

Instead of attacking Carlos continuously, alternate between:

```

Carlos
Carlos
Wiener

Carlos
Carlos
Wiener

Carlos
Carlos
Wiener

...

```

The valid Wiener login resets the failed-attempt counter after every two incorrect attempts.

---

# Step 5 — Prepare Password Payload

The password payload follows the same number of rows as the username payload.

Example:

| Username | Password |
|----------|----------|
| carlos | 123456 |
| carlos | password |
| wiener | peter |
| carlos | 12345678 |
| carlos | qwerty |
| wiener | peter |
| carlos | 123456789 |
| carlos | 12345 |
| wiener | peter |

Notice:

Every Wiener row always uses:

```

peter

```

---

# Step 6 — Start Attack

Launch the Intruder attack.

Because the IP counter keeps resetting, every Carlos password candidate is tested successfully without triggering the IP block.

---

# Step 7 — Identify Successful Login

Sort by:

- Status Code
- Response Length

Look for a response returning:

```

302 Found

```

with:

```

Location:
/my-account?id=carlos

```

instead of the normal failed-login response.

Successful credentials:

```

Username : carlos
Password : biteme

```

---

# Step 8 — Login as Carlos

Authenticate using:

```

Username : carlos
Password : biteme

```

The application redirects to:

```

/my-account?id=carlos

```

Lab solved successfully.

---

# Screenshots

## Lab Description

```
screenshots/Broken brute-force protection, IP block(1).png
```

---

## Burp Intruder Result

```
screenshots/image(438).png
```

---

## Lab Solved

```
screenshots/selesai.png
```

---

# Key Learning Points

## 1. IP Blocking Alone Is Not Enough

Blocking an IP after several failed logins does not guarantee protection if the application contains logical flaws.

---

## 2. Successful Authentication Reset the Counter

The application incorrectly resets the failed-login counter immediately after any successful login.

This behaviour allows an attacker to bypass the lockout indefinitely.

---

## 3. Request Order Matters

The attack only works when requests are processed sequentially.

Using Burp Resource Pool with:

```

Maximum Concurrent Requests = 1

```

ensures the requests arrive in the correct order.

---

## 4. Business Logic Vulnerabilities

This is not a software bug or memory corruption issue.

Instead, the vulnerability exists because of flawed application logic.

---

## 5. Real-World Impact

If an attacker knows one valid account (for example, their own account), they may exploit the application's flawed lockout logic to brute-force other users' passwords.

This can ultimately lead to account compromise.

---

# Defensive Recommendations

- Track failed logins per account, not only per IP.
- Avoid resetting failed-attempt counters immediately after successful authentication.
- Implement progressive delays between failed login attempts.
- Require MFA after repeated failures.
- Detect abnormal login behaviour across multiple accounts.
- Apply intelligent rate limiting.

---

# Skills Practiced

- Burp Intruder
- Pitchfork Attack
- Resource Pool Configuration
- Authentication Testing
- Brute-force Logic Analysis
- Business Logic Testing
- Login Workflow Analysis
- Response Analysis

---

# MITRE ATT&CK

| Technique | ID |
|------------|----|
| Password Guessing | T1110.001 |

---

---

# 🧠 Mentor Notes

This lab demonstrates that authentication security cannot be evaluated by checking account lockout mechanisms alone.

At first glance, the application appears to implement a secure defence by blocking an IP address after three consecutive failed login attempts.

Many developers would consider this sufficient protection against brute-force attacks.

However, penetration testing is not about testing individual security controls in isolation.

It is about understanding how the entire authentication workflow behaves.

---

## Understanding the Logic Flaw

The vulnerability exists because the application resets the IP-based failed login counter whenever **any account successfully authenticates**.

This creates an opportunity for an attacker who already owns a legitimate account.

Instead of waiting for the IP address to become blocked, the attacker deliberately performs two failed login attempts against the victim's account, then logs into their own account successfully.

```
Carlos -> Wrong Password
Carlos -> Wrong Password
Wiener -> Correct Password

IP Counter Reset

Carlos -> Wrong Password
Carlos -> Wrong Password
Wiener -> Correct Password
```

This sequence can be repeated indefinitely.

As a result, the attacker never reaches the lockout threshold while continuously brute-forcing another user's password.

The protection mechanism exists, but its business logic makes it ineffective.

---

## Why Resource Pool Was Important

One of the most valuable lessons from this lab is understanding why Burp Suite Resource Pool was configured with:

```
Maximum concurrent requests = 1
```

The attack depends on the exact order of requests.

If Burp sends multiple requests simultaneously, the server may process them in a different order.

For example:

```
Carlos
Carlos
Carlos
Wiener
```

instead of

```
Carlos
Carlos
Wiener
Carlos
Carlos
Wiener
```

When this happens, the IP becomes blocked before the successful login request is processed.

Using only one concurrent request guarantees that every request reaches the server sequentially, preserving the attack logic.

This demonstrates that exploitation sometimes depends more on request ordering than on the payload itself.

---

## Real-World Scenario

Imagine a corporate VPN portal.

An attacker legitimately owns a standard employee account.

Instead of attacking their own credentials, they continuously target the administrator's account.

```
Administrator -> Wrong Password
Administrator -> Wrong Password
Attacker      -> Successful Login

Counter Reset
```

By repeating this sequence thousands of times, the attacker bypasses the intended IP lockout protection.

Eventually, if the administrator uses a weak password, the attacker successfully compromises the account.

This is exactly why business logic testing is a critical component of professional penetration testing.

---

## Security Impact

If exploited in a production environment, this vulnerability may allow attackers to:

- Bypass IP-based brute-force protection.
- Perform unlimited online password guessing.
- Compromise privileged accounts protected only by passwords.
- Increase the likelihood of credential compromise without triggering defensive mechanisms.

Although no software vulnerability exists at the code level, the flawed authentication workflow significantly weakens the application's security.

---

## Mitigation

Developers should ensure that failed login counters are associated with the target account rather than being globally reset after any successful authentication.

Recommended improvements include:

- Track failed attempts per account.
- Track failed attempts per IP address.
- Track failed attempts per session.
- Avoid resetting counters for unrelated accounts.
- Introduce exponential backoff or temporary delays.
- Require Multi-Factor Authentication (MFA) for sensitive accounts.
- Log and monitor repeated failed login attempts.

A properly designed authentication system should never allow one user's successful login to reset another user's failed login history.

---

## Skills Practiced

During this lab, the following penetration testing skills were exercised:

- Authentication Testing
- Business Logic Testing
- Burp Suite Intruder
- Pitchfork Attack Configuration
- Resource Pool Configuration
- Sequential Request Execution
- Online Password Brute Force
- HTTP Response Analysis

---

## OWASP Top 10 Mapping

| Category | Mapping |
|----------|---------|
| OWASP Top 10 (2021) | A07 – Identification and Authentication Failures |

---

## MITRE ATT&CK Mapping

| Technique | Description |
|-----------|-------------|
| T1110 | Brute Force |
| T1110.001 | Password Guessing |

---

## Key Takeaway

> Authentication security is not only about limiting failed login attempts.

> It is equally important to ensure that authentication workflows cannot be manipulated to bypass those protections.

Professional penetration testers should always ask:

> "Can I abuse the application's business logic instead of attacking the security control directly?"

That mindset is what separates tool operators from professional penetration testers.

---

# Conclusion

This lab demonstrates that effective authentication security depends not only on implementing brute-force protection but also on ensuring that the underlying business logic cannot be abused.

Although the application attempted to prevent password guessing through IP-based lockout, the counter reset after a successful login introduced a logic flaw that completely defeated the protection mechanism.

By alternating valid and invalid authentication requests in a controlled sequence, it was possible to brute-force the victim's password without ever triggering the lockout.

This highlights the importance of evaluating authentication workflows from an attacker's perspective rather than relying solely on individual security controls.
