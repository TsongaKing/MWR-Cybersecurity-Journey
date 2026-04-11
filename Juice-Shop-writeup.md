# OWASP Juice Shop — Challenge Writeup

## Overview
OWASP Juice Shop is an intentionally vulnerable web application used for security training. This writeup documents the vulnerabilities discovered and exploited during the MWR CyberSec Week 6 capstone challenge.

**Target:** `http://[TARGET_IP]`  
**Application:** OWASP Juice Shop (Express ^4.21.0)

---

## 🔍 Enumeration

### Nmap Scan
```bash
nmap -sV -sC [TARGET_IP]
```

**Results:**
| Port | Service | Details |
|------|---------|---------|
| 22 | SSH | OpenSSH 9.6p1 Ubuntu |
| 80 | HTTP | OWASP Juice Shop |

**Key findings from headers:**
- `X-Recruiting: /#/jobs` — hiring page hint
- `robots.txt` disallows `/ftp` — points directly to sensitive files

### FTP Directory
Navigating to `/ftp` revealed exposed files:
```
acquisitions.md       — Confidential acquisition plans
coupons_2013.md.bak   — Old coupon codes
eastere.gg            — Easter egg file
package.json.bak      — Developer backup with dependency info
package-lock.json.bak — Full dependency tree
incident-support.kdbx — KeePass database
legal.md              — Legal information
```

**Lesson:** `robots.txt` is not a security control — it advertises hidden paths to attackers.

---

## 🎯 Challenges Completed

### 1. Score Board
**Category:** Miscellaneous  
**Method:** Navigate directly to `/#/score-board`  
**Lesson:** Hidden pages are not secure — they can be found through JavaScript analysis or guessing.

---

### 2. Confidential Document
**Category:** Sensitive Data Exposure  
**Method:** Access `http://[TARGET]/ftp/acquisitions.md`  
**Finding:** Internal acquisition plans exposed through publicly accessible FTP directory.  
**Lesson:** Never expose sensitive files through unauthenticated endpoints.

---

### 3. Login Admin (SQL Injection)
**Category:** Injection  
**Payload:**
```
Email: ' OR 1=1--
Password: anything
```

**How it works:**  
The SQL query becomes:
```sql
SELECT * FROM users WHERE email='' OR 1=1--' AND password='...'
```
`1=1` is always true, and `--` comments out the password check. This logs in as the first user (admin).

**Lesson:** Always use parameterised queries/prepared statements. Never concatenate user input into SQL queries.

---

### 4. JWT Token Analysis
**Category:** Sensitive Data Exposure  
After logging in, the JWT token revealed:

```json
{
  "data": {
    "email": "admin@juice-sh.op",
    "password": "0192023a7bbd73250516f069df18b500",
    "role": "admin"
  }
}
```

**Findings:**
- **Admin email:** `admin@juice-sh.op`
- **Exposed field:** `password` — should never be in a JWT token
- **Hash function:** MD5 (32 character hash — cryptographically broken)
- **Admin password:** `admin123` (cracked via CrackStation)

**Lesson:** JWTs are base64 encoded, NOT encrypted. Never include sensitive data like passwords in tokens. Use strong hashing algorithms (bcrypt, Argon2) for passwords.

---

### 5. Error Handling
**Category:** Security Misconfiguration  
**Method:** Navigate to `/rest/qwertyuiop`

**Exposed information:**
- Framework: Express ^4.21.0
- Internal file paths: `/juice-shop/build/routes/...`
- Full stack trace

**Lesson:** Production apps should show generic error messages to users while logging details privately server-side.

---

### 6. DOM XSS
**Category:** XSS  
**Payload:**
```html
<iframe src="javascript:alert(`xss`)">
```
**Location:** Search bar  
**Lesson:** User input rendered as HTML without sanitisation enables XSS.

---

### 7. Reflected XSS
**Category:** XSS  
**Payload:**
```
http://[TARGET]/#/track-result?id=<iframe src="javascript:alert(`xss`)">
```
**Lesson:** URL parameters reflected into the page without sanitisation enable reflected XSS.

---

### 8. Forged Review (Mess with Reviews)
**Category:** Broken Access Control  
**Method:**
1. Submit a review normally
2. Intercept the PUT request in DevTools
3. Modify the `author` field to another user's email:
```json
{
  "message": "Forged review!",
  "author": "jim@juice-sh.op"
}
```

**Lesson:** The server trusted the client-provided `author` field instead of verifying it against the session token. Always verify identity server-side.

---

### 9. Easter Egg & Nested Easter Egg
**Category:** Miscellaneous  
**Method:**
1. Access `/ftp/eastere.gg%2500.md` (Poison Null Byte bypass)
2. Found Base64 encoded string → decoded to ROT13 → decoded to path
3. Visited `/the/devs/are/so/funny/they/hid/an/easter/egg/within/the/easter/egg`
4. Found a 3D rotating orange in space 🍊

---

### 10. Bully Chatbot (Coupon)
**Category:** Miscellaneous  
**Method:** Persistently demanded a coupon in the support chatbot until it gave in.  
**Lesson:** Chatbots need proper rate limiting and should not be manipulated into revealing sensitive information.

---

## 🗺️ Attack Methodology

```
1. RECONNAISSANCE
   └── nmap scan → open ports, services, headers
   └── robots.txt → hidden paths
   └── FTP directory → exposed files

2. ENUMERATION  
   └── Read exposed files → sensitive data
   └── JavaScript source analysis → API endpoints
   └── Admin panel → user list, feedback

3. EXPLOITATION
   └── SQL Injection → authentication bypass
   └── JWT analysis → sensitive data exposure
   └── XSS → script injection
   └── Broken Access Control → privilege escalation

4. POST-EXPLOITATION
   └── Password cracking → MD5 → plaintext
   └── Admin panel access → user data
   └── Review manipulation → impersonation
```

---

## 🛡️ Vulnerabilities Summary

| Vulnerability | OWASP Category | Severity |
|--------------|----------------|----------|
| SQL Injection | A03:2021 Injection | Critical |
| Exposed FTP | A05:2021 Security Misconfiguration | High |
| Sensitive JWT Data | A02:2021 Cryptographic Failures | High |
| MD5 Password Hashing | A02:2021 Cryptographic Failures | High |
| DOM/Reflected XSS | A03:2021 Injection | High |
| Broken Access Control | A01:2021 Broken Access Control | High |
| Verbose Error Messages | A05:2021 Security Misconfiguration | Medium |

---

## 📝 Key Takeaways

1. **Enumeration is everything** — robots.txt, FTP, headers all revealed critical info
2. **Never trust client input** — SQL injection, XSS, forged reviews all exploited this
3. **JWTs are not encrypted** — sensitive data should never be stored in them
4. **MD5 is broken** — use bcrypt or Argon2 for password hashing
5. **Error messages leak info** — always use generic messages in production
6. **Defence in depth** — multiple layers of security are needed

---

## 🔗 References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [PortSwigger SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger XSS](https://portswigger.net/web-security/cross-site-scripting)
- [JWT.io](https://jwt.io)
- [CrackStation](https://crackstation.net)

---

> ⚠️ This writeup is for educational purposes only. All testing was performed in a controlled lab environment.
