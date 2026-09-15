# Lab: Brute-forcing a stay-logged-in cookie

## 🎯 Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** Authentication Vulnerabilities
- **Difficulty:** Practitioner
- **Lab Status:** ✅ Solved

---

# 📖 Lab Objective

The application provides a **Stay logged in** feature that stores authentication information inside a cookie.

The goal of this lab is to brute-force the victim's **stay-logged-in** cookie and gain access to Carlos's account without knowing his password.

---

# 🛠️ Steps

## 1. Login using the provided account

Login using the credentials provided by the lab.

```
Username: wiener
Password: peter
```

✅ Check the **Stay logged in** option before clicking **Log in**.

**Why?**

The application only creates the `stay-logged-in` cookie when this option is enabled. This cookie is the target of the attack.

---

## 2. Locate the authenticated request

Open **Burp Suite**.

Navigate to:

```
Proxy
→ HTTP History
```

Find the following request:

```
Method : GET
URL    : /my-account?id=wiener
Status : 200
```

Right-click the request and select:

```
Send to Intruder
```

**Why?**

This request already contains a valid authentication cookie, making it the ideal request to reuse for the attack.

---

## 3. Remove the session cookie

Inside Intruder, locate the Cookie header.

Example:

```http
Cookie:
stay-logged-in=<cookie>;
session=GUubp0NzXRmygUwEdNAZdpxJAWWLavuH
```

Delete the **session** cookie, leaving only:

```http
Cookie:
stay-logged-in=<cookie>
```

**Why?**

The objective is to authenticate only by forging the `stay-logged-in` cookie.

If the session cookie is left intact, the server may continue using the existing authenticated session instead of validating the forged cookie.

---

## 4. Change the target user

Modify the request URL:

From:

```
/my-account?id=wiener
```

To:

```
/my-account?id=carlos
```

**Why?**

We are no longer targeting our own account.

The goal is to generate a valid authentication cookie for **Carlos**.

---

## 5. Select the payload position

Highlight only the value of the `stay-logged-in` cookie.

Example:

```
stay-logged-in=
d2llbmVyOjUxZGMzMGRkYzQ3M2Q0M2E2MDExZTllYmJhNmNhNzcw
```

Click:

```
Add §
```

There should be **one payload position**.

**Why?**

Only the cookie value needs to change during the attack.

Everything else in the request remains identical.

---

## 6. Configure the payload

Payload type:

```
Simple list
```

Paste the **Candidate Passwords** provided by the lab into the payload list.

**Why?**

Burp Intruder will test every password in the supplied wordlist.

---

## 7. Configure Payload Processing

Under **Payload Processing**, add the following rules **in this exact order**:

### Rule 1

```
Hash → MD5
```

**Why?**

The application stores the password as an **MD5 hash** inside the cookie rather than in plaintext.

---

### Rule 2

```
Add Prefix:

carlos:
```

**Why?**

After hashing the password, the application constructs the cookie using the format:

```
username:md5(password)
```

For this attack, the username must be **Carlos**.

---

### Rule 3

```
Base64 Encode
```

**Why?**

The application Base64-encodes the entire string before storing it inside the cookie.

Final format:

```
Base64(
carlos:MD5(password)
)
```

---

## 8. Start the attack

Click:

```
Start attack
```

Burp Intruder will now generate a new cookie for every candidate password.

Each payload is processed like this:

```
Password
      │
      ▼
MD5 Hash
      │
      ▼
Add Prefix
(carlos:)
      │
      ▼
Base64 Encode
      │
      ▼
New stay-logged-in Cookie
      │
      ▼
Send Request
```

---

## 9. Identify the correct response

Most responses return:

```
Status Code: 302
```

Look for the single request that returns:

```
Status Code: 200
```

It will also have a significantly larger response length.

**Why?**

A **302** indicates the authentication failed and the user was redirected.

A **200 OK** indicates the forged cookie successfully authenticated as Carlos and the account page was returned.

---

## 10. Lab Solved

Once the request returns **HTTP 200**, Burp has successfully generated a valid stay-logged-in cookie for Carlos.

The browser automatically loads Carlos's account, and the lab is marked as solved.

---

# 🔍 Vulnerability Explanation

The application stores authentication information inside a cookie using the following structure:

```
Base64(
username:MD5(password)
)
```

Because the cookie is derived directly from the user's password hash, an attacker can recreate valid cookies by brute-forcing password candidates.

Instead of using a secure random authentication token, the application relies on predictable values derived from user credentials.

This makes the **Stay logged in** functionality vulnerable to brute-force attacks.

---

# 🛡️ Impact

If exploited in a real application, an attacker could:

- Gain unauthorized access to user accounts.
- Bypass the normal login process.
- Compromise any account with a weak password.
- Perform account takeover without stealing an active session.

---

# ✅ Remediation

Applications should never derive authentication cookies directly from user credentials.

Instead:

- Use cryptographically secure random tokens.
- Store the token server-side.
- Associate the token with the authenticated session.
- Expire and revoke remember-me tokens when necessary.
- Never store password hashes inside client-side cookies.

---

# 🧠 Mentor Notes

This lab demonstrates an insecure implementation of a **Remember Me** feature.

The vulnerability is **not** that MD5 is weak (although MD5 is deprecated). The real design flaw is using a password-derived value as the authentication token.

As a penetration tester, always inspect authentication cookies carefully.

When you encounter long strings inside cookies, ask yourself:

- Is it Base64?
- Is it a hash?
- Is it encrypted?
- Can I reconstruct it?
- Is it derived from predictable user data?

Understanding how an application builds its authentication mechanism is often more valuable than immediately launching brute-force attacks.
