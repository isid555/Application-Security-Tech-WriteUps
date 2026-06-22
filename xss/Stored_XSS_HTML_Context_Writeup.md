# Stored XSS into HTML Context with Nothing Encoded

**Name:** Siddharth R  
**Roll:** 23BCS10076  

## Description

The application is vulnerable to Stored Cross-Site Scripting (Stored XSS) in the blog comment functionality. User-supplied input submitted through comments is stored on the server and later rendered in the HTML response without proper encoding or sanitization.

Because the malicious payload is permanently stored by the application, every user who views the affected blog post executes the injected JavaScript code in their browser. In this lab, the vulnerability is demonstrated by storing a script that invokes the JavaScript `alert()` function.

---

## Steps to Exploit

1. Navigate to any blog post.
2. Scroll to the comment submission section.
3. Enter the following payload in the comment field:

```html
<script>alert(1)</script>
```

4. Fill in the required Name, Email, and Website fields.
5. Click **Post Comment**.
6. Return to the blog post page.
7. Observe that the stored JavaScript executes when the comment is rendered.
8. The alert dialog appears, solving the lab.

---

## Proof of Concept
![alt text](image-2.png)

![alt text](image-3.png)



### Payload

```html
<script>alert(1)</script>
```

### Stored Comment

```html
<script>alert(1)</script>
```

### Rendered Response

```html
<div class="comment">
    <script>alert(1)</script>
</div>
```

### Result

```text
Alert dialog displayed with value: 1
```

The malicious script is stored by the application and automatically executes whenever the vulnerable page is viewed.

---

## Impact

- Persistent execution of arbitrary JavaScript in user browsers.
- Theft of session cookies and authentication tokens.
- Account takeover opportunities.
- Phishing and social engineering attacks.
- Defacement or manipulation of web page content.
- Compromise of all users who view the malicious content.

---

## Mitigation / Remediation

1. Perform context-aware output encoding before rendering user input.
2. Sanitize user-generated content before storing or displaying it.
3. Implement a strong Content Security Policy (CSP).
4. Use secure templating frameworks that automatically escape output.
5. Validate all user input on the server side.
6. Restrict or sanitize HTML content submitted by users.
7. Conduct regular security testing for XSS vulnerabilities.

---

## CVSS Score

**CVSS v3.1 Score: 6.5 (Medium)**

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N
```

## CVSS Justification

**Attack Vector:** Network (Exploitable remotely through web requests)

**Attack Complexity:** Low (Simple script payload required)

**Privileges Required:** None (No authentication required)

**User Interaction:** Required (Victim must view the affected page)

**Scope:** Changed (Impact extends to users viewing the content)

**Confidentiality Impact:** Low (Potential access to session information)

**Integrity Impact:** Low (Attacker can modify page behavior)

**Availability Impact:** None (No service disruption observed)

---

## Conclusion

The application is vulnerable to Stored Cross-Site Scripting because user-supplied comments are stored and rendered without proper output encoding. An attacker can inject malicious JavaScript that executes whenever users view the affected page, potentially leading to session theft, phishing attacks, and account compromise. Proper input validation, output encoding, and content sanitization should be implemented to mitigate this vulnerability.
