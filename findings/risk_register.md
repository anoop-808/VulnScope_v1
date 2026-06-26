# Executive Risk Register

## Overview

This risk register summarizes the security findings identified during the VulnScope_v1 web application security assessment. Each finding has been assigned a unique vulnerability identifier (VULN-ID), a qualitative severity rating, and a quantitative risk score based on **Likelihood × Impact**.

The purpose of this register is to support risk prioritization and remediation planning while maintaining traceability across all project documentation.

---

# Risk Rating Methodology

| Likelihood | Description |
| ---------- | ----------- |
| 1          | Very Low    |
| 2          | Low         |
| 3          | Moderate    |
| 4          | High        |
| 5          | Very High   |

| Impact | Description |
| ------ | ----------- |
| 1      | Negligible  |
| 2      | Minor       |
| 3      | Moderate    |
| 4      | Major       |
| 5      | Critical    |

**Risk Score = Likelihood × Impact**

---

# Risk Register

| ID       | Finding                               | Likelihood | Impact | Risk Score | Severity                    | Status       |
| -------- | ------------------------------------- | ---------: | -----: | ---------: | --------------------------- | ------------ |
| VULN-001 | External Redirect                     |          4 |      3 |         12 | High                        | Open         |
| VULN-002 | Off-site Redirect                     |          4 |      3 |         12 | High                        | Open         |
| VULN-003 | Potential SQL Injection *(Suspected)* |          5 |      5 |         25 | High *(Pending Validation)* | Under Review |
| VULN-004 | Missing Content Security Policy       |          4 |      2 |          8 | Medium                      | Open         |
| VULN-005 | Missing Anti-CSRF Protection          |          4 |      3 |         12 | Medium                      | Open         |
| VULN-006 | Missing Anti-Clickjacking Protection  |          3 |      2 |          6 | Medium                      | Open         |
| VULN-007 | Cross-Domain Security Weakness        |          3 |      2 |          6 | Medium                      | Open         |
| VULN-008 | Missing HttpOnly Cookie Attribute     |          3 |      2 |          6 | Low                         | Open         |
| VULN-009 | SameSite Cookie Configuration         |          2 |      2 |          4 | Low                         | Open         |
| VULN-010 | Server Version Disclosure             |          2 |      2 |          4 | Low                         | Open         |
| VULN-011 | Private IP Address Disclosure         |          2 |      2 |          4 | Low                         | Open         |
| VULN-012 | Technology Fingerprinting             |          1 |      1 |          1 | Informational               | Accepted     |

---

# Risk Prioritization

## Immediate Attention

* VULN-001
* VULN-002
* VULN-003 *(Pending Manual Validation)*

## Short-Term Remediation

* VULN-004
* VULN-005
* VULN-006
* VULN-007

## Long-Term Hardening

* VULN-008
* VULN-009
* VULN-010
* VULN-011
* VULN-012

---

# Conclusion

The Risk Register provides a structured view of the assessment results by combining technical findings with risk prioritization. This approach supports informed remediation decisions and demonstrates how vulnerability assessment outputs can be translated into actionable security risk management.
