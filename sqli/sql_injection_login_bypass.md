# Security Lab Writeup

**Name:** Siddharth R
**Roll No:** 23bcs10076

---

# Lab: SQL Injection Vulnerability Allowing Login Bypass

---

## Title

**SQL Injection in Login Function Allowing Authentication Bypass as Administrator**

---

## Description

The application's login function is vulnerable to SQL Injection. User-supplied input in the `username` field is directly concatenated into a backend SQL query without sanitization or parameterization.

The application likely executes the following query during authentication:

```sql
SELECT * FROM users WHERE username = 'wiener' AND password = 'password123'
```

By injecting SQL syntax into the `username` parameter, an attacker can manipulate the query logic to completely bypass the password check and authenticate as any user — including privileged accounts such as `administrator` — without knowing their password.

---

## Steps to Exploit

1. Navigate to the application's login page.
2. Enter any value in the password field (e.g., `anything`).
3. Intercept the login request using **Burp Suite**.
4. Locate the `username` parameter in the intercepted POST request body.
5. Modify the `username` parameter value to:
   ```
   administrator'--
   ```
6. Forward the modified request.
7. Observe that the application logs you in as the `administrator` user without requiring a valid password.

---

## Proof of Concept

![alt text](image-1.png)

### Payload

```
administrator'--
```

### Original Query

```sql
SELECT * FROM users WHERE username = 'wiener' AND password = 'password123'
```

### Modified Query (after injection)

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'anything'
```

### Explanation

- The injected single quote `'` closes the string literal for the `username` field prematurely.
- `--` is an SQL comment delimiter that causes the database to ignore everything that follows — including the `AND password = '...'` condition entirely.
- The query now only checks if a user with `username = 'administrator'` exists in the database, with no password validation.
- Since the `administrator` account exists, the database returns that row, and the application grants full authenticated access.

---

## Impact

- **Complete authentication bypass** — an attacker can log in as any known username without a password.
- **Full administrative access** — logging in as `administrator` exposes all privileged functionality (user management, settings, sensitive data).
- **Horizontal privilege escalation** — any other username (regular users, moderators) can also be targeted with the same technique.
- **Potential for further exploitation** — once authenticated as an admin, the attacker can pivot to other attack surfaces (file upload, user enumeration, data export, etc.).
- Severe loss of confidentiality, integrity, and user trust.

---

## Mitigation / Remediation

1. **Use Parameterized Queries (Prepared Statements):** Bind user input as parameters, never concatenate it into query strings.

   ```python
   # Vulnerable
   query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"

   # Secure
   cursor.execute(
       "SELECT * FROM users WHERE username = %s AND password = %s",
       (username, password)
   )
   ```

2. **Hash Passwords Properly:** Store passwords as salted hashes (e.g., bcrypt, argon2). Even if SQLi is exploited, raw passwords should never be retrievable.

3. **Implement Strict Server-Side Input Validation:** Reject or sanitize input containing SQL metacharacters (`'`, `--`, `;`, `/*`, etc.) at the application layer.

4. **Apply the Principle of Least Privilege:** The database account used by the login function should only have `SELECT` permission on the `users` table — not `DROP`, `UPDATE`, or access to other tables.

5. **Implement Account Lockout / Rate Limiting:** Limit repeated failed login attempts to slow down brute-force and injection probing.

6. **Enable Web Application Firewall (WAF):** A WAF can detect and block common SQL injection patterns as a defense-in-depth measure.

7. **Conduct Regular Code Reviews and Penetration Testing:** Integrate SAST tools into the CI/CD pipeline and schedule periodic security assessments.

---

## CVSS Score

| Metric | Value |
|---|---|
| **CVSS Version** | 3.1 |
| **Score** | 9.8 (Critical) |
| **Vector String** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |

### CVSS Justification

| Metric | Value | Justification |
|---|---|---|
| **Attack Vector** | Network (AV:N) | Exploitable remotely via a standard HTTP login request |
| **Attack Complexity** | Low (AC:L) | No special conditions, timing, or prior knowledge required |
| **Privileges Required** | None (PR:N) | No authentication needed — this vulnerability bypasses authentication entirely |
| **User Interaction** | None (UI:N) | No user action required; attacker acts independently |
| **Scope** | Unchanged (S:U) | Impact remains within the application boundary |
| **Confidentiality Impact** | High (C:H) | Full administrative access exposes all application data |
| **Integrity Impact** | High (I:H) | Admin access allows modification or deletion of application data |
| **Availability Impact** | High (A:H) | Admin access may allow actions that disrupt or destroy application functionality |

> **Note:** This vulnerability scores significantly higher than a simple data-retrieval SQLi (like the category filter lab) because it grants full authenticated administrative access, with direct impact on Confidentiality, Integrity, and Availability.

---

## Comparison with Previous Lab

| Attribute | Category Filter SQLi | Login Bypass SQLi |
|---|---|---|
| **Injection Point** | GET parameter (`category`) | POST parameter (`username`) |
| **Payload** | `' OR 1=1--` | `administrator'--` |
| **Goal** | Retrieve hidden rows | Bypass authentication |
| **Auth Required** | No | No |
| **CVSS Score** | 5.3 (Medium) | 9.8 (Critical) |
| **Impact** | Read restricted data | Full admin account takeover |

---



**Name:** Siddharth R
**Roll No:** 23bcs10076
