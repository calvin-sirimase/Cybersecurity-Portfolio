# Access Control

PortSwigger Web Security Academy — Access Control

## Progress

- ✅ **13 labs solved**
- 🎯 Focus: authorization testing, privilege boundaries, horizontal/vertical privilege escalation, IDOR, method manipulation, and access-control bypasses.

## Completed Labs

| # | Lab | Status |
|---|---|---|
| 01 | [Unprotected admin functionality](./01.%20Unprotected_admin_functionality.md) | ✅ Solved |
| 02 | [Unprotected admin functionality with unpredictable URL](./02.%20Unprotected_admin_functionality%20with_unpredictable_URL.md) | ✅ Solved |
| 03 | [User role controlled by request parameter](./03.%20User%20role%20controlled%20by%20request%20parameter.md) | ✅ Solved |
| 04 | [User role can be modified in user profile](./04.%20User%20role%20can%20be%20modified%20in%20user%20profile.md) | ✅ Solved |
| 05 | [User ID controlled by request parameter](./05.%20User%20ID%20controlled%20by%20request%20parameter.md) | ✅ Solved |
| 06 | [User ID controlled by request parameter, with unpredictable user IDs](./06.%20User%20ID%20controlled%20by%20request%20parameter,%20with%20unpredictable%20user%20IDs.md) | ✅ Solved |
| 07 | [User ID controlled by request parameter with data leakage in redirect](./07.%20User%20ID%20controlled%20by%20request%20parameter%20with%20data%20leakage%20in%20redirect.md) | ✅ Solved |
| 08 | [User ID controlled by request parameter with password disclosure](./08.%20User%20ID%20controlled%20by%20request%20parameter%20with%20password%20disclosure.md) | ✅ Solved |
| 09 | [Insecure direct object references](./09.%20Insecure%20direct%20object%20references.md) | ✅ Solved |
| 10 | [URL-based access control can be circumvented](./10.%20URL-based%20access%20control%20can%20be%20circumvented.md) | ✅ Solved |
| 11 | [Method-based access control can be circumvented](./11.%20Method-based%20access%20control%20can%20be%20circumvented.md) | ✅ Solved |
| 12 | [Multi-step process with no access control on one step](./12.%20Multi-step%20process%20with%20no%20access%20control%20on%20one%20step.md) | ✅ Solved |
| 13 | [Referer-based access control](./13.%20Referer-based%20access%20control.md) | ✅ Solved |

## Core Concepts Practiced

- Horizontal privilege escalation
- Vertical privilege escalation
- IDOR / insecure direct object references
- User ID manipulation
- Role manipulation
- Administrative functionality exposure
- URL-based authorization
- HTTP method-based authorization
- Multi-step authorization
- Referer-based access control
- Data leakage through redirects
- Authorization boundary testing

## Techniques / Tools

- Burp Suite Proxy
- Burp Suite Repeater
- HTTP request manipulation
- Parameter manipulation
- User ID substitution
- HTTP method manipulation
- Header manipulation
- Referer modification
- Multi-step workflow analysis
- Response comparison

## Pentesting Mindset

Authentication answers:

> **"Who are you?"**

Access control answers:

> **"What are you allowed to do?"**

A valid authenticated session does not prove that the user is authorized to access every object or perform every action.

A useful testing model is:

```text
Authenticated User
       ↓
Identify sensitive endpoint
       ↓
Identify object / role / action parameter
       ↓
Test with another user's identifier
       ↓
Test lower-privileged account
       ↓
Test alternate HTTP method
       ↓
Test multi-step workflow
       ↓
Compare response / impact
       ↓
Validate authorization boundary
```

## Key Lessons

- Never assume an unpredictable URL is an authorization control.
- Never trust client-controlled role or user-ID parameters.
- Test both horizontal and vertical privilege boundaries.
- Test whether authorization is enforced consistently across HTTP methods.
- Test every step of multi-step privileged workflows.
- Treat headers such as Referer as untrusted input.
- Validate impact rather than stopping at a different HTTP response.

## Status

**Completed ✅**

## Next Learning Area

**CSRF → SQL Injection → XSS → File Upload → XXE → SSRF → Business Logic → API Security**

Access-control techniques should also be revisited during future testing because authorization flaws frequently combine with other vulnerabilities to increase impact.
