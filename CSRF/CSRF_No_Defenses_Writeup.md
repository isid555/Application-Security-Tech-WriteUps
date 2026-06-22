# CSRF Vulnerability with No Defenses

**Name:** Siddharth R  
**Roll:** 23BCS10076  

## Description

The application is vulnerable to Cross-Site Request Forgery (CSRF) in the email change functionality. The endpoint responsible for updating a user's email address accepts authenticated requests without validating their origin.

The application does not implement any CSRF defenses such as anti-CSRF tokens, SameSite cookie protections, or origin validation. As a result, an attacker can craft a malicious web page that causes a victim's browser to submit a forged request while the victim is authenticated.

In this lab, the vulnerability is exploited to change the victim's email address without their knowledge or consent.

---

## Steps to Exploit

1. Log in using the provided credentials:

```text
Username: wiener
Password: peter
```

2. Navigate to the email update functionality.
3. Change the email address and intercept the resulting request using Burp Suite.
4. Identify the vulnerable endpoint:

```http
POST /my-account/change-email
```

5. Generate a CSRF Proof-of-Concept (PoC) using Burp Suite or manually create an HTML form.
6. Create a malicious HTML page that automatically submits a request to the email change endpoint.
7. Upload the exploit to the exploit server.
8. Verify that the exploit works by viewing the exploit page.
9. Deliver the exploit to the victim.
10. The victim's email address is changed automatically, solving the lab.

---

## Proof of Concept
![alt text](image.png)


### CSRF Payload

```html
<form method="POST" action="https://YOUR-LAB-ID.web-security-academy.net/my-account/change-email">
    <input type="hidden" name="email" value="attacker@web-security-academy.net">
</form>

<script>
    document.forms[0].submit();
</script>
```

### Attack Flow

1. Victim is logged into the application.
2. Victim visits the attacker's page.
3. The malicious form is automatically submitted.
4. The browser includes the victim's session cookie.
5. The server processes the request as if it originated from the victim.
6. The email address is updated successfully.

### Result

```text
Victim's email address changed without authorization.
```

---

## Impact

- Unauthorized modification of user account information.
- Account recovery mechanisms may be compromised.
- Increased risk of account takeover.
- Loss of user trust and account integrity.
- Potential abuse of authenticated user privileges.
- Foundation for more advanced CSRF attacks affecting sensitive actions.

---

## Mitigation / Remediation

1. Implement anti-CSRF tokens for all state-changing requests.
2. Validate the Origin and Referer headers.
3. Use SameSite cookie attributes where appropriate.
4. Require re-authentication for sensitive account actions.
5. Avoid using GET requests for state-changing operations.
6. Implement user confirmation mechanisms for critical actions.
7. Conduct regular security testing for CSRF vulnerabilities.

---

## CVSS Score

**CVSS v3.1 Score: 6.5 (Medium)**

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:N
```

## CVSS Justification

**Attack Vector:** Network (Exploitable remotely via a malicious webpage)

**Attack Complexity:** Low (Simple HTML form submission)

**Privileges Required:** None (Attacker requires no account privileges)

**User Interaction:** Required (Victim must visit the malicious page)

**Scope:** Unchanged (Impact remains within the application)

**Confidentiality Impact:** None (No direct data disclosure)

**Integrity Impact:** High (Unauthorized modification of account data)

**Availability Impact:** None (No service disruption observed)

---

## Conclusion

The application is vulnerable to Cross-Site Request Forgery because sensitive account actions can be performed without verifying the legitimacy of requests. An attacker can force authenticated users to perform unintended actions, such as changing their email address. Implementing anti-CSRF protections and validating request origins are essential to prevent exploitation.
