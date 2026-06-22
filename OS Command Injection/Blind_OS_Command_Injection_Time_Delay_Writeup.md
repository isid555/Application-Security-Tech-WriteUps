# Blind OS Command Injection with Time Delays

**Name:** Siddharth R  
**Roll:** 23BCS10076  

## Description

The application is vulnerable to Blind OS Command Injection in the feedback functionality. User-supplied input is incorporated directly into a system shell command without proper sanitization or validation.

Because the command output is not returned in the HTTP response, the vulnerability is considered *blind*. However, an attacker can still verify successful command execution by triggering observable side effects such as delays in the server response.

In this lab, the vulnerability exists in the `email` parameter of the feedback submission request. By injecting shell operators and a time-delay command, an attacker can cause the application server to delay its response, confirming command execution.

---

## Steps to Exploit

1. Navigate to the Feedback page of the application.
2. Fill in the feedback form with any values.
3. Intercept the request using Burp Suite.
4. Locate the `email` parameter in the intercepted request.
5. Modify the parameter value to:

```text
x||ping+-c+10+127.0.0.1||
```

6. Forward the modified request.
7. Observe that the server response is delayed by approximately 10 seconds.
8. The delay confirms successful OS command injection.

---

## Proof of Concept
![alt text](image-1.png)
![alt text](image-2.png)

### Payload

```text
x||ping+-c+10+127.0.0.1||
```

### Original Command

```bash
feedback_processor --email=user@example.com
```

### Injected Command

```bash
feedback_processor --email=x||ping -c 10 127.0.0.1||
```

### Result

The application response is delayed by approximately 10 seconds, demonstrating that the injected operating system command is executed by the server.

---

## Impact

- Remote execution of arbitrary operating system commands.
- Potential compromise of the underlying server.
- Disclosure of sensitive system information.
- Possibility of lateral movement within the environment.
- Service disruption through resource-intensive commands.
- Complete system compromise if chained with additional vulnerabilities.

---

## Mitigation / Remediation

1. Avoid invoking operating system commands with user-controlled input.
2. Use safe APIs and libraries instead of shell commands whenever possible.
3. Implement strict server-side input validation and sanitization.
4. Apply allow-list validation for all user inputs.
5. Use parameterized process execution methods that do not invoke a shell.
6. Run application services with the least privileges necessary.
7. Implement logging and monitoring for suspicious command execution attempts.
8. Conduct regular security reviews and penetration testing.

---

## CVSS Score

**CVSS v3.1 Score: 7.5 (High)**

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N
```

## CVSS Justification

**Attack Vector:** Network (Exploitable remotely through web requests)

**Attack Complexity:** Low (Simple payload required)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No user involvement needed)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Potential access to sensitive system information)

**Integrity Impact:** None (No direct modification demonstrated in this lab)

**Availability Impact:** None (Only a temporary response delay was observed)

---

## Conclusion

The application is vulnerable to Blind OS Command Injection through the feedback functionality. Although command output is not directly visible, successful exploitation can be verified through time-based techniques. This vulnerability could potentially lead to full system compromise if leveraged by an attacker and should be remediated immediately.
