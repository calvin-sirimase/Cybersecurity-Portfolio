# Weak Password Reset

## Module Information

| Category | Value |
|----------|-------|
| Platform | TryHackMe |
| Learning Path | Jr Penetration Tester |
| Room | Guided Pentest: Web |
| Task | Task 4 |
| Vulnerability | Weak Password Reset |
| Difficulty | Easy |

---

# Objective

Analyze the password reset functionality and determine whether weaknesses in the reset process can be abused to compromise another user's account.

---

# Background

During the previous task (IDOR), it was discovered that the administrator account belongs to:

```
Sarah Mitchell
s.mitchell@recruitx.thm
```

The next objective is to determine whether the password reset functionality can be abused to gain access to this account.

---

# Step 1 — Understanding the Reset Flow

Navigate to:

```
http://TARGET_IP/reset.php
```

The application requests an email address and generates a password reset token.

### Evidence

![Reset Password Form](./screenshot/Task%204%20-%20Weak%20Password%20Reset/01-reset-password-page.png)

---

# Step 2 — Generate a Token for Our Own Account

Using the registered candidate account:

```
calvin@recruitx.thm
```

Generate a password reset token.

The application immediately returns:

- Reset Token
- Reset URL

Example:

```
Reset Token

745576
```

```
/reset.php?token=745576&email=calvin%40recruitx.thm
```

### Evidence

![Own Token](./screenshot/Task%204%20-%20Weak%20Password%20Reset/02-own-reset-token.png)

---

# Step 3 — Analyze the Vulnerability

Several observations can be made:

- The reset token is displayed directly to the user.
- No email verification is required.
- Tokens consist of only six numeric digits.
- Reset URL is fully exposed.

This behavior completely defeats the purpose of sending password reset emails.

---

# Step 4 — Generate Administrator Token

Enter the administrator email:

```
s.mitchell@recruitx.thm
```

The application generates another token.

Example:

```
533682
```

Reset URL:

```
/reset.php?token=533682&email=s.mitchell%40recruitx.thm
```

### Evidence

![Administrator Token](./screenshot/Task%204%20-%20Weak%20Password%20Reset/03-admin-reset-token.png)

---

# Step 5 — Reset Administrator Password

Open the generated reset URL.

Create a new password.

Example:

```
Password123!
```

Submit the form.

### Evidence

![Reset Password](./screenshot/Task%204%20-%20Weak%20Password%20Reset/04-reset-admin-password.png)

---

# Step 6 — Login as Administrator

Login using

Email

```
s.mitchell@recruitx.thm
```

Password

```
Password123!
```

Login succeeds.

### Evidence

![Administrator Login](./screenshot/Task%204%20-%20Weak%20Password%20Reset/05-admin-login.png)

---

# Step 7 — Administrator Dashboard

After authentication the application grants administrator privileges.

New menu items become available:

- Dashboard
- Admin Panel
- Manage Users

### Evidence

![Administrator Dashboard](./screenshot/Task%204%20-%20Weak%20Password%20Reset/06-admin-dashboard.png)

---

# Step 8 — Admin Panel Access

The Admin Panel exposes privileged administrative functionality.

Examples include:

- User Management
- Jobs
- Applications
- Reports
- Upload
- Settings

### Evidence

![Admin Panel](./screenshot/Task%204%20-%20Weak%20Password%20Reset/07-admin-panel.png)

---

# Vulnerability Analysis

## Root Cause

The password reset implementation contains several serious security flaws.

### 1. Reset Token Disclosure

The application returns the password reset token directly to the requester instead of delivering it only through email.

Example:

```
Reset Token

533682
```

Impact

Anyone can reset another user's password.

---

### 2. Predictable Token Space

The token contains only six numeric digits.

```
000000
↓

999999
```

Only one million possible combinations exist.

Impact

Small search space increases susceptibility to brute-force attacks.

---

### 3. No Ownership Verification

The application never verifies that the requester actually owns the supplied email address.

Impact

Attackers can generate reset links for arbitrary users.

---

### 4. Sensitive Information in URL

Reset URLs include:

```
token=

email=
```

inside GET parameters.

Impact

Sensitive information may be exposed through:

- Browser history
- Proxy logs
- Web server logs
- Referrer headers

---

# Attack Chain

This task demonstrates why vulnerabilities should never be viewed in isolation.

```
IDOR
        ↓
Administrator Email Disclosure
        ↓
Weak Password Reset
        ↓
Administrator Password Reset
        ↓
Administrator Login
        ↓
Admin Panel Access
```

This is an excellent example of **vulnerability chaining**, where multiple medium-risk issues combine into a full account compromise.

---

# Security Recommendations

The application should implement the following controls.

- Never display reset tokens to users.
- Deliver reset links exclusively via email.
- Use cryptographically secure random tokens.
- Increase token entropy to at least 128 bits.
- Set token expiration times.
- Invalidate tokens after first use.
- Apply rate limiting.
- Implement request throttling.
- Log password reset attempts.
- Notify users whenever a password reset occurs.

---

# MITRE ATT&CK Mapping

| Technique | Description |
|-----------|-------------|
| T1078 | Valid Accounts |
| T1110 | Brute Force (possible against weak token space) |

---

# OWASP Mapping

- Broken Authentication
- Identification and Authentication Failures
- Security Misconfiguration

---

# Skills Practiced

- Password Reset Analysis
- Authentication Testing
- Account Takeover
- Token Analysis
- Vulnerability Chaining
- Web Application Testing
- Evidence Collection
- Penetration Test Reporting

---

# Lessons Learned

This task demonstrates that authentication features are often more dangerous than login pages themselves.

Although neither the IDOR nor the password reset weakness alone would necessarily result in complete compromise, chaining both vulnerabilities together leads directly to administrator account takeover.

This reinforces a core penetration testing principle:

> Medium-risk vulnerabilities frequently become Critical when combined.

```

---

## 📁 Screenshot yang saya sarankan

Supaya konsisten dengan dokumentasi sebelumnya, gunakan struktur berikut:

```
Task 4 - Weak Password Reset/

01-reset-password-page.png
02-own-reset-token.png
03-admin-reset-token.png
04-reset-admin-password.png
05-admin-login.png
06-admin-dashboard.png
07-admin-panel.png
```

Saya juga menyarankan setelah Task 5 (Admin Panel Access), Task 6 (Remote Code Execution), dan Task 7 (Attack Chain) selesai, kita membuat satu dokumen penutup **`07-Final-Pentest-Report.md`** yang menyajikan seluruh engagement dalam format laporan penetration test profesional, bukan sekadar write-up per task. Dokumen seperti itu akan menjadi salah satu bagian terkuat di portofolio GitHub kamu.
