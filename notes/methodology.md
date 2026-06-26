# Assessment Methodology

## Overview

This project documents a web application security assessment performed against the OWASP Juice Shop vulnerable application using OWASP ZAP. The assessment combines manual exploration with automated vulnerability scanning to identify common web application security weaknesses while following a structured penetration testing methodology.

The objective of this assessment was to understand the application's attack surface, enumerate accessible endpoints, identify potential security vulnerabilities, and document findings in a professional penetration testing format.

---

# Assessment Scope

**Target Application**

* OWASP Juice Shop
* Local Deployment (Docker)
* URL: http://localhost:3000

**Assessment Type**

* Authenticated: No
* External Network: No
* Local Lab Environment

---

# Lab Environment

| Component             | Details          |
| --------------------- | ---------------- |
| Host Operating System | Kali Linux       |
| Target Application    | OWASP Juice Shop |
| Deployment            | Docker Container |
| Assessment Tool       | OWASP ZAP        |
| Browser               | Mozilla Firefox  |
| Proxy                 | ZAP Local Proxy  |

---

# Assessment Phases

## Phase 1 – Environment Preparation

The target application was deployed locally using Docker. OWASP ZAP was configured as the interception proxy, and browser traffic was routed through the proxy to capture HTTP requests and responses.

---

## Phase 2 – Manual Exploration

The application was manually explored before launching automated scans.

Activities included:

* Browsing available products
* Navigating shopping cart functionality
* Exploring search functionality
* Reviewing product pages
* Inspecting available REST API endpoints
* Identifying exposed application resources
* Mapping accessible functionality

This phase helped establish the application's attack surface and ensured that OWASP ZAP discovered as many endpoints as possible before active testing.

---

## Phase 3 – Automated Spidering

OWASP ZAP passively collected requests generated during manual interaction and automatically mapped discovered URLs, API endpoints, static resources, and application components.

This process produced a comprehensive site tree used during the active assessment phase.

---

## Phase 4 – Active Vulnerability Assessment

OWASP ZAP Active Scan was performed against discovered endpoints.

The scanner evaluated the application against multiple vulnerability categories, including:

* SQL Injection
* Cross-Site Scripting (XSS)
* Command Injection
* Server-Side Code Injection
* Directory Traversal
* XML External Entity (XXE)
* Server-Side Template Injection
* Information Disclosure
* Security Header Validation
* HTTP Configuration Weaknesses

The scan was allowed to continue until completion to maximize coverage.

---

# Evidence Collection

Evidence collected during the assessment included:

* Manual exploration screenshots
* Active scan progress
* HTTP request captures
* ZAP session files
* Endpoint-specific scan results
* Assessment documentation

---

# Documentation Approach

Assessment activities were documented throughout the engagement rather than after completion. This approach ensured that manual observations, evidence, and automated findings accurately reflected the testing process.

---

# Limitations

This assessment was performed against a deliberately vulnerable training application within a controlled local environment. Findings are intended for educational and portfolio purposes and should not be interpreted as representative of production environments.

---

# Outcome

The resulting documentation demonstrates a structured web application security assessment workflow, combining manual reconnaissance, automated vulnerability scanning, evidence collection, risk analysis, and professional reporting.
