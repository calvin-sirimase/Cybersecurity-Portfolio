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
Screenshot/Broken brute-force protection, IP block(1).png
```

---

## Burp Intruder Result

```
Screenshot/image(438).png
```

---

## Lab Solved

```
Screenshot/selesai.png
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

# Conclusion

This lab demonstrates that effective authentication security depends not only on implementing brute-force protection but also on ensuring that the underlying business logic cannot be abused.

Although the application attempted to prevent password guessing through IP-based lockout, the counter reset after a successful login introduced a logic flaw that completely defeated the protection mechanism.

By alternating valid and invalid authentication requests in a controlled sequence, it was possible to brute-force the victim's password without ever triggering the lockout.

This highlights the importance of evaluating authentication workflows from an attacker's perspective rather than relying solely on individual security controls.
