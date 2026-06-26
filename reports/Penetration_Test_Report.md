# Penetration Test Report

## Project Information

| Field               | Details                             |
| ------------------- | ----------------------------------- |
| Project Name        | VulnScope_v1                        |
| Assessment Type     | Web Application Security Assessment |
| Target              | OWASP Juice Shop                    |
| URL                 | http://localhost:3000               |
| Testing Environment | Local Docker Deployment             |
| Operating System    | Kali Linux                          |
| Assessment Tool     | OWASP ZAP 2.17.0                    |
| Browser             | Mozilla Firefox                     |

---

# Executive Summary

A web application security assessment was conducted against the OWASP Juice Shop application deployed within a controlled local Docker environment. The objective of the assessment was to identify common web application vulnerabilities using a combination of manual exploration and automated vulnerability scanning.

Manual interaction with the application was performed to enumerate accessible functionality, including product browsing, shopping cart operations, search functionality, and REST API endpoints. OWASP ZAP was then used to perform active vulnerability scanning against discovered resources.

The assessment identified multiple findings across several risk levels, including High, Medium, Low, and Informational alerts. High-risk findings primarily involved open redirect behavior and potential SQL injection indicators, while medium and low-risk findings highlighted security header weaknesses, cookie configuration issues, and information disclosure.

This assessment was performed solely within a local laboratory environment using the intentionally vulnerable OWASP Juice Shop application for educational and portfolio purposes.

---

# Scope

## Included

* Product endpoints
* User endpoints
* Admin endpoints
* Captcha endpoints
* Memories endpoints
* REST API resources
* Static resources discovered by OWASP ZAP

## Excluded

* Authentication brute force
* Denial of Service testing
* Docker host assessment
* Operating system assessment

---

# Assessment Methodology

The assessment followed four phases:

1. Environment Preparation
2. Manual Reconnaissance
3. Automated Spidering
4. Active Vulnerability Scanning

Traffic was intercepted through the OWASP ZAP proxy while interacting with the application. The active scanner then tested discovered endpoints for common web application vulnerabilities.

---

# Assessment Tools

* OWASP ZAP 2.17.0
* Mozilla Firefox
* Docker
* Kali Linux
* OWASP Juice Shop

---

# Findings Summary

The assessment identified multiple security observations across the targeted REST API endpoints of the OWASP Juice Shop application. Findings were generated through targeted OWASP ZAP Active Scans and reviewed against manual observations where applicable.

Each finding has been assigned a unique vulnerability identifier (VULN-ID) to ensure consistent traceability throughout the assessment documentation.

| ID       | Finding                               | Severity         | Validation Status         |
| -------- | ------------------------------------- | ---------------- | ------------------------- |
| VULN-001 | External Redirect                     | High             | Confirmed                 |
| VULN-002 | Off-site Redirect                     | High             | Confirmed                 |
| VULN-003 | Potential SQL Injection               | High (Suspected) | Pending Manual Validation |
| VULN-004 | Missing Content Security Policy (CSP) | Medium           | Confirmed                 |
| VULN-005 | Missing Anti-CSRF Protection          | Medium           | Confirmed                 |
| VULN-006 | Missing Anti-Clickjacking Protection  | Medium           | Confirmed                 |
| VULN-007 | Cross-Domain Security Weakness        | Medium           | Confirmed                 |
| VULN-008 | Missing HttpOnly Cookie Attribute     | Low              | Confirmed                 |
| VULN-009 | SameSite Cookie Configuration         | Low              | Confirmed                 |
| VULN-010 | Server Version Disclosure             | Low              | Confirmed                 |
| VULN-011 | Private IP Address Disclosure         | Low              | Confirmed                 |
| VULN-012 | Technology Fingerprinting             | Informational    | Confirmed                 |

---

## Assessment Observations

* Redirect-related findings represent the highest confirmed risks identified during the assessment.
* Several medium-risk findings indicate missing defensive security controls that should be addressed as part of secure application hardening.
* Low-risk findings primarily relate to information disclosure and security configuration improvements.
* `VULN-003` remains under manual review and should not be considered a confirmed SQL Injection vulnerability until additional testing has been completed.

The use of vulnerability identifiers improves traceability between this report, the consolidated findings, the manual validation report, and the risk register.


---

# Evidence Collected

The following evidence was collected during the assessment:

* Manual exploration screenshots
* Active scan progress
* OWASP ZAP HTML report
* HTTP requests and responses
* Alert details
* Endpoint-specific scan results
* ZAP session files

---

# Conclusion

The assessment successfully demonstrated a structured web application penetration testing workflow against a deliberately vulnerable application. Manual reconnaissance combined with automated testing allowed the identification of multiple security weaknesses while generating professional assessment documentation suitable for educational and portfolio purposes.
