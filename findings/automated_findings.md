# Automated Findings

# Overview

Targeted OWASP ZAP Active Scans were performed against selected REST API endpoints identified during manual reconnaissance.

Assessment focused on the following resources:

- /rest/admin
- /rest/user
- /rest/products
- /rest/captcha
- /rest/memories

Each endpoint was assessed individually and exported as CSV reports for analysis.

---

# Security Checks Performed

OWASP ZAP evaluated the selected endpoints against multiple vulnerability categories including:

- SQL Injection (SQLi)
- Cross-Site Scripting (Reflected)
- Cross-Site Scripting (Stored)
- Cross-Site Scripting (DOM)
- Directory Traversal
- Remote Code Execution
- Command Injection
- Server-Side Code Injection
- XML External Entity (XXE)
- Server-Side Template Injection (SSTI)
- Information Disclosure
- Missing Security Headers
- HTTP Configuration Weaknesses
- Input Validation Issues

---

# Scan Coverage

The assessment included targeted testing of the following application components:

| Endpoint | Assessment |
|----------|------------|
| /rest/admin | Completed |
| /rest/user | Completed |
| /rest/products | Completed |
| /rest/captcha | Completed |
| /rest/memories | Completed |

---

# Exported Scan Results

Individual scan reports were exported for documentation and analysis.

Available reports include:

- admin_active_scan.csv
- api_active_scan.csv
- assets_active_scan.csv
- ftp_active_scan.csv
- media_active_scan.csv
- memories_active_scan.csv
- products_active_scan.csv
- socket.io_active_scan.csv
- user_active_scan.csv

---

# Initial Observations

The automated assessment identified several security observations requiring further review. These include configuration weaknesses, information disclosure opportunities, and input validation testing across exposed REST endpoints.

The detailed vulnerability analysis and associated risk ratings are documented within the penetration testing report.

---

# Automated Security Findings

## Overview

The following findings were generated through targeted OWASP ZAP Active Scans against selected REST API endpoints within the OWASP Juice Shop application.

Automated scanning provides an efficient method for identifying potential security weaknesses; however, findings should always be manually validated before being considered confirmed vulnerabilities.

---

| ID       | Finding                               | Severity         | Source    | Validation Status         |
| -------- | ------------------------------------- | ---------------- | --------- | ------------------------- |
| VULN-001 | External Redirect                     | High             | OWASP ZAP | Confirmed                 |
| VULN-002 | Off-site Redirect                     | High             | OWASP ZAP | Confirmed                 |
| VULN-003 | Potential SQL Injection               | High (Suspected) | OWASP ZAP | Pending Manual Validation |
| VULN-004 | Missing Content Security Policy (CSP) | Medium           | OWASP ZAP | Confirmed                 |
| VULN-005 | Missing Anti-CSRF Protection          | Medium           | OWASP ZAP | Confirmed                 |
| VULN-006 | Missing Anti-Clickjacking Protection  | Medium           | OWASP ZAP | Confirmed                 |
| VULN-007 | Cross-Domain Security Weakness        | Medium           | OWASP ZAP | Confirmed                 |
| VULN-008 | Missing HttpOnly Cookie Attribute     | Low              | OWASP ZAP | Confirmed                 |
| VULN-009 | SameSite Cookie Configuration         | Low              | OWASP ZAP | Confirmed                 |
| VULN-010 | Server Version Disclosure             | Low              | OWASP ZAP | Confirmed                 |
| VULN-011 | Private IP Address Disclosure         | Low              | OWASP ZAP | Confirmed                 |
| VULN-012 | Technology Fingerprinting             | Informational    | OWASP ZAP | Confirmed                 |

---

## Summary

The automated assessment successfully identified multiple security observations across the targeted REST API endpoints. Most findings relate to missing security controls and configuration weaknesses. One finding (`VULN-003`) represents a suspected SQL Injection that requires manual verification before it can be classified as a confirmed vulnerability.


---

# Summary

Targeted automated scanning successfully evaluated multiple high-value REST API endpoints using OWASP ZAP Active Scan. The exported results provide the basis for vulnerability analysis, remediation recommendations, and overall risk assessment documented throughout this project.
