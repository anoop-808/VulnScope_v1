# Manual Findings

## Overview

Prior to launching automated vulnerability scans, manual exploration of the OWASP Juice Shop application was performed to understand the application's functionality, identify accessible attack surfaces, and generate realistic user traffic for OWASP ZAP.

---

# Observation 1 – Application Deployment

The OWASP Juice Shop application was successfully deployed inside a Docker container and accessed locally through:

http://localhost:3000

The application loaded without errors and presented the default product catalog.

Evidence:
- screenshots/01_juice_shop_welcome_screen.png

---

# Observation 2 – Product Enumeration

The product catalog exposed numerous items available for anonymous users.

No authentication was required to browse products, product descriptions, pricing information, or reviews.

This confirmed that multiple API endpoints were publicly accessible.

---

# Observation 3 – Shopping Cart Interaction

Products were successfully added to the shopping basket.

The application updated the basket dynamically using backend API requests.

Evidence:

- screenshots/02_product_added_to_basket.png

---

# Observation 4 – Product Review Inspection

Product review functionality was inspected.

User-generated content was displayed within the application.

Review content represents a potential attack surface for:

- Cross-Site Scripting (XSS)
- Input Validation Weaknesses
- Stored Content Injection

Evidence:

- screenshots/03_product_review_interaction.png

---

# Observation 5 – Application Enumeration

Manual navigation exposed several accessible components including:

- Product APIs
- REST endpoints
- Static resources
- Media files
- Socket.IO communication
- Shopping cart functionality

These resources were later targeted during automated assessment.

---

# Observation 6 – ZAP Active Scan

An OWASP ZAP Active Scan was initiated after sufficient application exploration.

Evidence collected during scanning includes:

- Active scan progress
- HTTP requests
- Socket.IO traffic
- Endpoint-specific testing

Evidence:

- evidence/01_active_scan_progress.png
- evidence/02_socketio_requests_captured.png

---

## Application Exploration

The application was manually explored to understand its overall structure and user functionality. The following activities were performed:

- Browsed the product catalog
- Viewed product details
- Added products to the shopping basket
- Accessed product reviews
- Observed application notifications and responses
- Interacted with various user interface components

These interactions generated realistic application traffic for subsequent analysis.

---

## Attack Surface Enumeration

Application traffic captured by OWASP ZAP revealed several accessible REST API endpoints and application components.

The assessment identified the following high-value resources:

- REST API
- Product endpoints
- User endpoints
- Administrative endpoints
- Captcha functionality
- Memories endpoint
- Static media resources
- Socket.IO communication

These endpoints were selected for targeted active vulnerability assessment.

---

## Targeted Active Assessment

Rather than performing a single application-wide scan, individual active scans were executed against selected REST API resources to provide focused security testing.

The following endpoints were assessed:

- /rest/admin
- /rest/user
- /rest/products
- /rest/captcha
- /rest/memories

OWASP ZAP generated endpoint-specific scan results which were exported for further analysis.

---

## Evidence Collected

Evidence gathered during the manual assessment includes:

- Juice Shop deployment and application interface
- Product interaction
- Shopping basket functionality
- OWASP ZAP site tree
- Active scan execution
- Captured HTTP requests
- Socket.IO request monitoring

---

# Manual Security Findings

| ID       | Finding                               | Severity         | Status                     |
| -------- | ------------------------------------- | ---------------- | -------------------------- |
| VULN-001 | External Redirect                     | High             | Confirmed                  |
| VULN-002 | Off-site Redirect                     | High             | Confirmed                  |
| VULN-003 | Potential SQL Injection               | High (Suspected) | Manual Validation Required |
| VULN-004 | Missing Content Security Policy (CSP) | Medium           | Confirmed                  |
| VULN-005 | Missing Anti-CSRF Protection          | Medium           | Confirmed                  |
| VULN-006 | Missing Anti-Clickjacking Protection  | Medium           | Confirmed                  |
| VULN-007 | Cross-Domain Security Weakness        | Medium           | Confirmed                  |
| VULN-008 | Missing HttpOnly Cookie Attribute     | Low              | Confirmed                  |
| VULN-009 | SameSite Cookie Configuration         | Low              | Confirmed                  |
| VULN-010 | Server Version Disclosure             | Low              | Confirmed                  |
| VULN-011 | Private IP Address Disclosure         | Low              | Confirmed                  |
| VULN-012 | Technology Fingerprinting             | Informational    | Confirmed                  |

> **Note:** `VULN-003` remains a suspected SQL Injection finding identified through automated testing and requires dedicated manual validation before it can be classified as a confirmed vulnerability.


---

# Summary

Manual exploration successfully mapped the application's exposed functionality and provided sufficient coverage for automated vulnerability assessment.

The information collected during this phase significantly improved endpoint discovery prior to active security testing.
