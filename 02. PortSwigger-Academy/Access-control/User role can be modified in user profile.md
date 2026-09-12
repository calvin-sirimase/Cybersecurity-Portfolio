# PortSwigger Web Security Academy

## Lab: User role can be modified in user profile

- **Category:** Access Control → Vertical Privilege Escalation
- **Difficulty:** Apprentice
- **Status:** Solved ✅

## Objective

Access the `/admin` panel and delete the user `carlos`.

## Concept

The profile update endpoint accepts a user-controlled `roleid` parameter without properly restricting which fields a normal user is allowed to modify.

This is a **mass assignment / parameter tampering** vulnerability that allows privilege escalation.

## Tools

- Burp Suite
- Burp Repeater
- HTTP request/response analysis
- JSON parameter manipulation

## Steps

1. Log in using `wiener:peter`.
2. Open **My Account** and update the email address.
3. Send the `POST /my-account/change-email` request to Burp Repeater.
4. Observe that the response contains `"roleid": 1`.
5. Modify the JSON request body by adding `"roleid": 2`.
6. Send the modified request.
7. Verify that the response shows `"roleid": 2`.
8. Browse to `/admin`.
9. Delete `carlos`.

## Attack Flow

```text
Normal User
    ↓
Update profile
    ↓
Discover roleid field
    ↓
Add "roleid": 2
    ↓
Server accepts unauthorized field
    ↓
Privilege escalation
    ↓
Access /admin
    ↓
Delete carlos
```

## Key Takeaway

Never trust client-controlled profile fields for authorization. Server-side allowlisting should prevent users from modifying sensitive attributes such as `roleid`.

## Result

**Lab solved successfully. ✅**

## Next Lab

**Horizontal Privilege Escalation — User ID controlled by request parameter with unpredictable user IDs**
