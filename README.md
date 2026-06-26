# 🛡️ VulnScope_v1

### Web Application Security Assessment using OWASP ZAP

> **VulnScope_v1** is the fifth project in the **THRAGG (Threat Hunting, Recon & Automated Gap Analysis Gateway)** cybersecurity portfolio. This project demonstrates a structured web application security assessment against the intentionally vulnerable **OWASP Juice Shop** application using **OWASP ZAP**, combining manual reconnaissance, targeted vulnerability scanning, evidence collection, and professional security reporting.

---

# 📖 Project Overview

Modern web applications are frequent targets for attacks such as SQL Injection, Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF), and insecure server configurations. Identifying these weaknesses before deployment is a critical part of an organization's secure software development lifecycle.

VulnScope_v1 simulates the workflow of a junior Application Security Engineer or SOC Analyst performing a web application security assessment. The project follows a structured methodology that begins with manual exploration to understand the application's functionality and attack surface, followed by targeted automated scanning using OWASP ZAP. The assessment concludes with evidence collection, vulnerability analysis, risk evaluation, and professional documentation.

Rather than relying solely on automated tools, this project emphasizes understanding the application's behavior, selecting high-value REST API endpoints for focused testing, and documenting findings in a manner consistent with real-world security assessments.

---

## 🎯 Assessment Target

The assessment was performed against a locally deployed instance of **OWASP Juice Shop** running inside a Docker container.

<p align="center">
    <img src="screenshots/01_juice_shop_welcome_screen.png" width="90%">
</p>

The application served as the assessment target for manual reconnaissance, attack surface mapping, business logic analysis, and targeted OWASP ZAP vulnerability scanning.

---

# ❗ Problem Statement

Organizations deploy web applications that process sensitive user information and business-critical operations. Misconfigurations, insecure coding practices, and insufficient input validation can introduce exploitable vulnerabilities that increase organizational risk.

The objective of this project is to demonstrate how a structured web application security assessment can identify potential weaknesses before they are exploited, while producing documentation that supports remediation efforts and security decision-making.

---

# 🎯 Project Objectives

* Deploy and assess the OWASP Juice Shop application within a controlled local laboratory.
* Perform manual reconnaissance to understand application functionality and enumerate exposed resources.
* Conduct targeted OWASP ZAP Active Scans against selected REST API endpoints.
* Analyze scan results and identify potential security weaknesses.
* Document findings, evidence, and remediation recommendations using professional reporting practices.
* Demonstrate practical web application security assessment techniques applicable to AppSec and SOC workflows.

---

# ⭐ Key Features

* Manual application reconnaissance and attack surface mapping.
* Targeted REST API vulnerability assessment using OWASP ZAP.
* HTTP request and response analysis.
* Automated vulnerability scanning with exported scan results.
* Risk categorization and remediation planning.
* Professional penetration testing documentation.
* Organized evidence collection with screenshots and reports.
* Portfolio-ready project structure following industry documentation practices.

---

# 🛠️ Technology Stack

| Category           | Technology       |
| ------------------ | ---------------- |
| Operating System   | Kali Linux       |
| Target Application | OWASP Juice Shop |
| Deployment         | Docker           |
| Security Tool      | OWASP ZAP 2.17.0 |
| Browser            | Mozilla Firefox  |
| Documentation      | Markdown         |
| Version Control    | Git & GitHub     |

---

# 🧠 Skills Demonstrated

* Web Application Security Assessment
* REST API Enumeration
* Manual Security Reconnaissance
* OWASP ZAP Active & Passive Scanning
* HTTP Traffic Analysis
* Vulnerability Analysis
* Risk Assessment
* Security Documentation
* Technical Report Writing
* Evidence Collection and Organization

---

# 📊 Project Metrics

This section provides a high-level summary of the assessment, allowing readers to quickly understand the scope, scale, and outcomes of the project.

## Assessment Overview

| Metric | Value |
|---------|-------|
| Project Name | VulnScope_v1 |
| Assessment Type | Web Application Security Assessment |
| Target Application | OWASP Juice Shop |
| Target URL | http://localhost:3000 |
| Deployment Method | Docker |
| Operating System | Kali Linux |
| Security Tool | OWASP ZAP 2.17.0 |
| Browser | Mozilla Firefox |

---

## Assessment Statistics

| Metric | Result |
|---------|---------|
| HTTP Requests Analyzed | ~3,500+ |
| REST Endpoints Assessed | 5 |
| Scan Reports Generated | 10 CSV Reports + HTML Report |
| Evidence Screenshots | 6+ |
| Documentation Files | 7 |
| Assessment Reports | 1 Professional Report |

---

## Alert Summary

| Severity | Count |
|----------|------:|
| 🔴 High | 3 |
| 🟠 Medium | 12 |
| 🟡 Low | 12 |
| 🔵 Informational | 12 |
| **Total Alerts** | **39** |

> **Note:** Alert counts are based on OWASP ZAP findings generated during targeted active scans. Potential vulnerabilities should always be manually validated before being considered confirmed security issues.

---

## Assessment Scope

| Activity | Status |
|----------|:------:|
| Docker Deployment | ✅ |
| OWASP ZAP Configuration | ✅ |
| Manual Application Reconnaissance | ✅ |
| Attack Surface Enumeration | ✅ |
| REST API Discovery | ✅ |
| Targeted Active Scanning | ✅ |
| HTTP Request Analysis | ✅ |
| Evidence Collection | ✅ |
| Vulnerability Documentation | ✅ |
| Professional Reporting | ✅ |

---

## Targeted REST API Assessment

The following high-value application resources were manually selected and assessed using targeted OWASP ZAP Active Scans:

- `/rest/admin`
- `/rest/user`
- `/rest/products`
- `/rest/captcha`
- `/rest/memories`

This targeted assessment approach enabled focused testing of critical application functionality while producing endpoint-specific scan reports for further analysis.

---

## Project Deliverables

The assessment produced a complete set of technical documentation and supporting evidence.

---

## 📄 Professional Assessment Report

<p align="center">
    <img src="screenshots/06_html_report_overview.png" width="90%" alt="OWASP ZAP HTML Report">
</p>

The assessment concluded with a professionally generated OWASP ZAP HTML report supported by structured documentation, manual validation, executive risk analysis, and assessment evidence. Together, these deliverables demonstrate a complete web application security assessment workflow rather than a scanner-only evaluation.

### Documentation

* Professional Penetration Test Report
* Assessment Methodology
* Manual Security Findings
* Automated Security Findings
* Consolidated Findings
* Executive Risk Register
* Manual Validation Report
* Business Logic Assessment
* Remediation Recommendations
* Technical References

### Evidence

* OWASP ZAP HTML Report
* Endpoint-specific CSV Reports
* HTTP Request Analysis
* Assessment Screenshots
* Scan Evidence
* ZAP Session Files


---

# 🔍 Lab Architecture & Assessment Methodology

This project follows a structured web application security assessment workflow that combines manual reconnaissance with targeted automated vulnerability scanning. Rather than relying solely on automated tools, the assessment emphasizes understanding application behavior, identifying the attack surface, and validating security observations through professional documentation.

---

# 🏗️ Lab Environment

| Component | Configuration |
|-----------|---------------|
| Host Operating System | Kali Linux |
| Target Application | OWASP Juice Shop |
| Deployment Platform | Docker |
| Web Browser | Mozilla Firefox |
| Security Assessment Tool | OWASP ZAP 2.17.0 |
| Target URL | http://localhost:3000 |

---

# 🏛️ Assessment Architecture

```text
                 Kali Linux
                     │
                     ▼
          Docker Container Engine
                     │
                     ▼
           OWASP Juice Shop
          (http://localhost:3000)
                     │
                     ▼
           Mozilla Firefox Browser
                     │
             HTTP / HTTPS Traffic
                     │
                     ▼
            OWASP ZAP Local Proxy
                     │
                     ▼
      Manual Reconnaissance & Enumeration
                     │
                     ▼
      Targeted Active Vulnerability Scans
                     │
                     ▼
    HTML Reports • CSV Reports • Evidence
                     │
                     ▼
 Professional Security Documentation
```

---

# 🔄 Assessment Workflow

The assessment followed a structured workflow similar to that used during a professional web application security engagement.

### Phase 1 — Environment Preparation

- Deploy OWASP Juice Shop using Docker.
- Verify application availability.
- Configure OWASP ZAP as the interception proxy.
- Configure Mozilla Firefox to route traffic through ZAP.

---

### Phase 2 — Manual Reconnaissance

The application was manually explored before initiating automated testing.

Activities included:

- Browsing available products.
- Reviewing product pages.
- Adding items to the shopping basket.
- Exploring available user functionality.
- Observing application behavior.
- Capturing HTTP requests.

This phase allowed the application's attack surface to be understood before automated scanning.

---

### 🔍 Manual Exploration

<p align="center">
    <img src="screenshots/02_product_added_to_basket.png" width="85%">
</p>

Before launching automated scans, the application was manually explored to understand its functionality, identify accessible endpoints, and improve attack surface coverage. This included browsing products, interacting with the shopping basket, and observing application workflows.

---

### Phase 3 — Attack Surface Enumeration

Using traffic generated during manual interaction, OWASP ZAP identified accessible application resources including:

- REST API endpoints
- Administrative functionality
- Product resources
- User services
- Captcha services
- Memories endpoint
- Static media resources
- Socket.IO communication

These resources formed the scope of the targeted security assessment.

---

### Phase 4 — Targeted Active Vulnerability Assessment

Rather than scanning the entire application indiscriminately, targeted Active Scans were executed against selected REST API endpoints.

Endpoints assessed:

- `/rest/admin`
- `/rest/user`
- `/rest/products`
- `/rest/captcha`
- `/rest/memories`

This approach enabled focused testing while producing endpoint-specific reports for later analysis.

### 📡 OWASP ZAP Active Scan

<p align="center">
    <img src="evidence/01_active_scan_progress.png" width="90%" alt="OWASP ZAP Active Scan Progress">
</p>

After manual reconnaissance and endpoint discovery, targeted Active Scans were executed against selected REST API endpoints. This approach focused testing on critical application functionality while generating detailed vulnerability reports for further analysis.

---

### Phase 5 — Evidence Collection & Reporting

Assessment outputs included:

- HTML security report
- CSV scan reports
- Screenshots
- HTTP request captures
- Assessment documentation
- Penetration Test Report

All evidence was organized into a structured repository suitable for portfolio presentation.

---

---

## 🧠 Business Logic Assessment

<p align="center">
    <img src="screenshots/03_product_review_interaction.png" width="85%" alt="Business Logic Assessment">
</p>

Although OWASP ZAP excels at identifying technical vulnerabilities, business logic testing requires manual interaction with application workflows. During the assessment, product interaction, shopping basket functionality, product reviews, and user navigation were manually explored to understand expected application behaviour and complement the automated vulnerability assessment.

---

# 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Docker | Deploy the vulnerable web application |
| OWASP Juice Shop | Target application |
| Mozilla Firefox | Manual interaction with the application |
| OWASP ZAP | Proxy interception, spidering, passive analysis, active vulnerability scanning, and report generation |
| Git | Version control |
| GitHub | Portfolio hosting |
| Markdown | Technical documentation |

---

```text
VulnScope_v1/
│
├── evidence/
│
├── findings/
│   ├── automated_findings.md
│   ├── business_logic_assessment.md
│   ├── findings.md
│   ├── manual_findings.md
│   ├── manual_validation.md
│   └── risk_register.md
│
├── notes/
│
├── reports/
│
├── scan_results/
│
├── screenshots/
│
├── zap_session/
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 📌 Assessment Methodology

The assessment followed a methodology that closely reflects industry-standard web application security testing practices:

1. Environment Preparation
2. Manual Application Exploration
3. Attack Surface Enumeration
4. Targeted Active Vulnerability Assessment
5. Evidence Collection
6. Vulnerability Analysis
7. Risk Assessment
8. Professional Reporting

This structured approach ensures that automated scan results are interpreted within the context of observed application behavior, improving both the accuracy and quality of the assessment.

---

# 🔎 Consolidated Vulnerability Summary

| ID           | Finding                               | Severity           | Validation Status            |
| ------------ | ------------------------------------- | ------------------ | ---------------------------- |
| **VULN-001** | External Redirect                     | High               | ✅ Confirmed                  |
| **VULN-002** | Off-site Redirect                     | High               | ✅ Confirmed                  |
| **VULN-003** | Potential SQL Injection               | High *(Suspected)* | ⏳ Manual Validation Required |
| **VULN-004** | Missing Content Security Policy (CSP) | Medium             | ✅ Confirmed                  |
| **VULN-005** | Missing Anti-CSRF Protection          | Medium             | ✅ Confirmed                  |
| **VULN-006** | Missing Anti-Clickjacking Protection  | Medium             | ✅ Confirmed                  |
| **VULN-007** | Cross-Domain Security Weakness        | Medium             | ✅ Confirmed                  |
| **VULN-008** | Missing HttpOnly Cookie Attribute     | Low                | ✅ Confirmed                  |
| **VULN-009** | SameSite Cookie Configuration         | Low                | ✅ Confirmed                  |
| **VULN-010** | Server Version Disclosure             | Low                | ✅ Confirmed                  |
| **VULN-011** | Private IP Address Disclosure         | Low                | ✅ Confirmed                  |
| **VULN-012** | Technology Fingerprinting             | Informational      | ✅ Confirmed                  |

> **Traceability:** Every vulnerability identifier is referenced consistently throughout the project documentation, including the Penetration Test Report, Manual Findings, Automated Findings, Risk Register, and Manual Validation Report.

### 🚨 High-Risk Findings

<p align="center">
    <img src="screenshots/04_high_risk_alerts.png" width="90%" alt="OWASP ZAP High-Risk Alerts">
</p>

The targeted assessment identified multiple security observations across the tested endpoints. Findings were reviewed, categorized by severity, assigned unique VULN identifiers, and documented within the consolidated findings, manual validation report, and executive risk register.

---

## 📌 Validation Status

The assessment combines automated scanning with analyst review.

* **Confirmed** findings were validated through manual inspection or configuration analysis.
* **Suspected** findings require additional manual testing before being classified as confirmed vulnerabilities.
* This approach reduces false positives and reflects professional penetration testing methodology.


---

# 🔴 High-Risk Findings

The assessment identified several high-risk observations requiring immediate attention in a production environment.

| Finding | Description |
|---------|-------------|
| External Redirect | User-controlled redirects may allow phishing or malicious redirection attacks. |
| Off-site Redirect | Insufficient validation of redirect destinations could expose users to untrusted websites. |
| Potential SQL Injection | Automated testing identified potential SQL Injection behavior requiring manual verification before confirmation. |

---

# 🟠 Medium-Risk Findings

Medium-risk observations primarily related to missing security controls and browser protection mechanisms.

Examples include:

- Missing Anti-CSRF Protection
- Weak Content Security Policy (CSP)
- Missing Content Security Policy Header
- Missing Anti-Clickjacking Protection
- Cross-Domain Security Weaknesses

These issues may increase the application's exposure to client-side attacks if left unaddressed.

---

# 🟡 Low-Risk Findings

Low-risk findings generally involved security hardening opportunities.

Examples include:

- Cookies missing HttpOnly attribute
- SameSite cookie configuration issues
- Server version disclosure
- Private IP disclosure
- Minor information leakage

Although individually lower in severity, these findings contribute to the application's overall security posture.

---

# 🔵 Informational Findings

Informational alerts provide additional visibility into application behavior without representing immediate vulnerabilities.

Examples include:

- Security header observations
- Technology identification
- Configuration details
- Application response characteristics

These observations support future security assessments and asset profiling.

---

# 🛡️ OWASP Top 10 (2021) Mapping

| OWASP Category | Assessment Relevance |
|---------------|----------------------|
| A01: Broken Access Control | Administrative endpoint review |
| A03: Injection | Potential SQL Injection testing |
| A05: Security Misconfiguration | Missing security headers and CSP issues |
| A07: Identification & Authentication Failures | User endpoint assessment |
| A08: Software & Data Integrity Failures | Redirect behavior observations |

---

# 🎯 MITRE ATT&CK Mapping

| Tactic | Technique | Relevance |
|---------|-----------|-----------|
| Initial Access | T1190 - Exploit Public-Facing Application | Web application assessment |
| Discovery | T1595 - Active Scanning | Attack surface enumeration |
| Credential Access | T1110 - Brute Force (Consideration) | Authentication review |
| Collection | T1056 - Input Capture (Awareness) | User input validation assessment |

> **Note:** The MITRE ATT&CK mappings represent defensive context for the assessment and do not imply exploitation during testing.

---

# 📸 Assessment Evidence

Evidence collected throughout the assessment includes:

- OWASP Juice Shop deployment
- Manual application exploration
- Product interaction
- Shopping basket functionality
- OWASP ZAP Site Tree
- Active Scan execution
- High-risk alert summary
- Medium-risk alert summary
- HTML report overview
- HTTP request and response captures

---

# 💡 Key Security Recommendations

Based on the assessment, the following security improvements are recommended for production web applications:

- Validate and sanitize all user input.
- Use parameterized database queries.
- Implement CSRF protection.
- Configure a restrictive Content Security Policy.
- Apply secure cookie attributes (`HttpOnly`, `Secure`, `SameSite`).
- Restrict and validate redirect destinations.
- Remove unnecessary server information from responses.
- Perform regular vulnerability assessments and penetration testing.
- Integrate security testing into the Secure Software Development Lifecycle (SSDLC).

---

# 📌 Assessment Outcome

The assessment successfully demonstrated a structured web application security testing workflow consisting of reconnaissance, attack surface mapping, targeted vulnerability assessment, evidence collection, and professional reporting.

The findings highlight common web application security risks while reinforcing the importance of combining automated scanning with manual analysis to produce meaningful and actionable security assessments.

---

# 🚀 Conclusion & Portfolio Value

## 🧠 Learning Outcomes

This project provided practical experience in performing a structured web application security assessment using industry-recognized tools and methodologies.

Key learning outcomes include:

- Understanding the workflow of a web application security assessment.
- Configuring and using OWASP ZAP as an interception proxy.
- Performing manual reconnaissance before automated testing.
- Identifying and prioritizing high-value REST API endpoints.
- Conducting targeted Active Scans against selected application resources.
- Interpreting automated vulnerability assessment results.
- Collecting and organizing technical evidence.
- Writing professional penetration testing documentation.
- Mapping findings to recognized security frameworks.
- Presenting technical work in a portfolio-ready format.

---

# ⚔️ Challenges Faced

During the assessment, several practical challenges were encountered that mirror real-world security testing scenarios.

These included:

- Configuring the browser to correctly route traffic through the OWASP ZAP proxy.
- Understanding the relationship between manual exploration and automated scanning.
- Managing long-running Active Scans against multiple REST API endpoints.
- Organizing exported reports, evidence, and screenshots into a structured repository.
- Differentiating between automated tool findings and vulnerabilities requiring manual verification.

Overcoming these challenges strengthened both technical troubleshooting skills and security assessment methodology.

---

# 📈 Future Improvements

Future versions of this project may include:

- Authenticated web application assessments.
- Manual verification of selected findings.
- Business logic security testing.
- API-specific security testing using dedicated tooling.
- Integration with Burp Suite for comparative analysis.
- CI/CD security testing automation.
- Expanded reporting with CVSS scoring.
- Automated evidence generation and reporting.

---

# 📂 Repository Structure

```text
VulnScope_v1/
│
├── evidence/
├── findings/
├── notes/
├── reports/
├── scan_results/
├── screenshots/
├── zap_session/
├── README.md
├── LICENSE
└── .gitignore
```

---

## 📈 Assessment Maturity

This project demonstrates a structured security assessment workflow rather than a scanner-only approach.

The assessment included:

* ✅ Manual Reconnaissance
* ✅ Attack Surface Enumeration
* ✅ Targeted OWASP ZAP Active Scanning
* ✅ Manual Validation of Findings
* ✅ Executive Risk Register
* ✅ Business Logic Assessment
* ✅ Professional Penetration Test Report
* ✅ Evidence Collection
* ✅ Technical Documentation

This layered methodology reflects practices commonly followed during professional web application security assessments.

---

## 📊 Project Evolution

| Milestone                         | Status |
| --------------------------------- | :----: |
| Lab Setup                         |    ✅   |
| Manual Reconnaissance             |    ✅   |
| Attack Surface Enumeration        |    ✅   |
| Targeted Vulnerability Assessment |    ✅   |
| Documentation & Reporting         |    ✅   |
| Vulnerability Traceability        |    ✅   |
| Executive Risk Register           |    ✅   |
| Manual Validation                 |    ✅   |
| Business Logic Assessment         |    ✅   |
| Portfolio Documentation           |    ✅   |

---

# 📚 References

This project was completed using publicly available security resources and industry best practices, including:

- OWASP ZAP
- OWASP Juice Shop
- OWASP Top 10 (2021)
- OWASP Testing Guide
- OWASP ASVS
- MITRE ATT&CK Framework
- CWE (Common Weakness Enumeration)
- WASC Threat Classification

---

# 📄 License

This project is licensed under the **MIT License**.

---

# 👨‍💻 Author

**B. Giri Anoop**

Cybersecurity Student | SOC Analyst Aspirant | Application Security Enthusiast

---

> **VulnScope_v1 demonstrates a complete web application security assessment lifecycle, from reconnaissance and attack surface enumeration to targeted vulnerability testing, evidence collection, and professional reporting. It reflects the practical skills required for SOC Analyst and Application Security roles while contributing to the broader THRAGG cybersecurity portfolio.**
