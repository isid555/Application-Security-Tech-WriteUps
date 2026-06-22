# Username Enumeration via Different Responses

**Name:** Siddharth R  
**Roll:** 23BCS10076  

## Description

The application is vulnerable to username enumeration and password brute-force attacks due to inconsistent authentication responses.

When an invalid username is supplied, the application responds with a message indicating that the username is invalid. However, when a valid username is supplied with an incorrect password, the application returns a different error message. This discrepancy allows attackers to identify valid usernames.

Once a valid username has been discovered, an attacker can perform a password brute-force attack using a list of candidate passwords until valid credentials are identified.

---

## Steps to Exploit

### Phase 1: Username Enumeration

1. Navigate to the login page.
2. Submit an invalid username and password.
3. Intercept the request using Burp Suite.
4. Locate the following request:

```http
POST /login
```

5. Send the request to Burp Intruder.
6. Mark the username parameter as the payload position.

```text
username=§invalid-user§&password=test123
```

7. Select the **Sniper** attack type.
8. Load the supplied username wordlist.
9. Start the attack.
10. Review the responses and compare the response lengths.
11. Identify the username that returns a different response message such as:

```text
Incorrect password
```

instead of:

```text
Invalid username
```

12. Record the valid username.

---

### Phase 2: Password Brute Force

1. Replace the username value with the valid username discovered earlier.
2. Clear the previous payload position.
3. Mark the password parameter as the payload position.

```text
username=valid-user&password=§password§
```

4. Load the supplied password wordlist.
5. Start the attack.
6. Review the response status codes.
7. Identify the password that produces a:

```text
302 Found
```

response instead of:

```text
200 OK
```

8. Record the valid password.

---

### Phase 3: Authentication

1. Log in using the identified username and password.
2. Access the user account page.
3. The lab is solved successfully.

---
![alt text](image.png)
## Proof of Concept

### Username Enumeration Request

```http
POST /login HTTP/1.1

username=§candidate-user§&password=test123
```

### Enumeration Indicators

#### Invalid Username

```text
Invalid username
```

#### Valid Username

```text
Incorrect password
```

---

### Password Brute Force Request

```http
POST /login HTTP/1.1

username=identified-user&password=§candidate-password§
```

### Success Indicator

```http
HTTP/1.1 302 Found
Location: /my-account
```

### Result

```text
Valid username identified.
Valid password discovered.
Successful authentication achieved.
```

---

## Impact

- Disclosure of valid usernames.
- Increased effectiveness of password brute-force attacks.
- Unauthorized account access.
- Elevated risk of credential stuffing attacks.
- Potential compromise of sensitive user information.
- Weakening of overall authentication security.

---

## Mitigation / Remediation

1. Use generic authentication error messages.

```text
Invalid username or password
```

2. Ensure identical responses for valid and invalid usernames.
3. Implement account lockout or rate-limiting mechanisms.
4. Enforce strong password policies.
5. Enable multi-factor authentication (MFA).
6. Monitor and alert on repeated authentication failures.
7. Apply CAPTCHA protections where appropriate.

---

## CVSS Score

**CVSS v3.1 Score: 5.3 (Medium)**

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N
```

## CVSS Justification

**Attack Vector:** Network (Exploitable remotely through web requests)

**Attack Complexity:** Low (Simple response comparison)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No victim interaction required)

**Scope:** Unchanged (Impact remains within the application)

**Confidentiality Impact:** Low (Disclosure of valid usernames and credentials)

**Integrity Impact:** None (No modification of data observed)

**Availability Impact:** None (No service disruption observed)

---

## Conclusion

The application is vulnerable to username enumeration because authentication responses differ between invalid usernames and invalid passwords. This allows attackers to identify valid accounts and significantly improves the success rate of password brute-force attacks. Consistent error handling, rate limiting, and strong authentication controls should be implemented to mitigate this vulnerability.
