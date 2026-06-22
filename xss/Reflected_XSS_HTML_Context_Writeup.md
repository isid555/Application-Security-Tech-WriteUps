# Reflected XSS into HTML Context with Nothing Encoded

**Name:** Siddharth R  
**Roll:** 23BCS10076  

## Description

The application is vulnerable to Reflected Cross-Site Scripting (XSS) in the search functionality. User-supplied input from the search parameter is reflected directly into the HTML response without any encoding or sanitization.

Because the input is rendered within the HTML context, an attacker can inject arbitrary JavaScript code that executes in the victim's browser. In this lab, the vulnerability is demonstrated by injecting a script that invokes the JavaScript `alert()` function.

---

## Steps to Exploit

1. Navigate to the application homepage.
2. Locate the search functionality.
3. Enter the following payload into the search box:

```html
<script>alert(1)</script>
```

4. Click the **Search** button.
5. Observe that the injected JavaScript executes.
6. The alert dialog appears, solving the lab.

---

## Proof of Concept
![alt text](image.png)

![alt text](image-1.png)

### Payload

```html
<script>alert(1)</script>
```

### Vulnerable Response

```html
<h1>Search Results for:
<script>alert(1)</script>
</h1>
```

### Result

```text
Alert dialog displayed with value: 1
```

The browser interprets the injected script tag and executes the JavaScript code.

---

## Impact

- Execution of arbitrary JavaScript in the victim's browser.
- Theft of session cookies and authentication tokens.
- Account takeover opportunities.
- Phishing and credential theft attacks.
- Unauthorized actions performed on behalf of users.
- Loss of user trust and application integrity.

---

## Mitigation / Remediation

1. Perform context-aware output encoding for all user-supplied data.
2. Validate and sanitize user input on the server side.
3. Implement a strong Content Security Policy (CSP).
4. Use secure templating frameworks that automatically escape output.
5. Avoid rendering raw user input directly into HTML.
6. Conduct regular security testing for XSS vulnerabilities.
7. Apply secure coding practices during development.

---

## CVSS Score

**CVSS v3.1 Score: 6.1 (Medium)**

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N
```

## CVSS Justification

**Attack Vector:** Network (Exploitable remotely through a web request)

**Attack Complexity:** Low (Simple payload required)

**Privileges Required:** None (No authentication required)

**User Interaction:** Required (Victim must load the malicious page)

**Scope:** Changed (Impact extends to the victim's browser session)

**Confidentiality Impact:** Low (Potential access to sensitive user data)

**Integrity Impact:** Low (Attacker can manipulate page content)

**Availability Impact:** None (No service disruption observed)

---

## Conclusion

The application is vulnerable to Reflected Cross-Site Scripting because user input is reflected into the HTML response without encoding. An attacker can inject arbitrary JavaScript that executes in a victim's browser, potentially leading to session theft, phishing, and account compromise. Proper output encoding and input validation should be implemented to eliminate this vulnerability.
