<<<<<<< HEAD
﻿<div align="center">

# 🛡️ Phishing Email Detection & Awareness System

### SOC Analyst Simulation — Phishing Investigation & Threat Documentation

[![Task](https://img.shields.io/badge/Internship-Future%20Interns-blueviolet?style=for-the-badge&logo=shield)](https://futureinterns.com)
[![Domain](https://img.shields.io/badge/Domain-Cyber%20Security-red?style=for-the-badge&logo=hackthebox)](https://github.com)
[![Task](https://img.shields.io/badge/Task-02-orange?style=for-the-badge)](https://github.com)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge&logo=checkmarx)](https://github.com)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[![Markdown](https://img.shields.io/badge/Docs-Markdown-lightgrey?style=flat-square&logo=markdown)](https://www.markdownguide.org)
[![VS Code](https://img.shields.io/badge/Editor-VS%20Code-007ACC?style=flat-square&logo=visualstudiocode)](https://code.visualstudio.com)
[![GitHub](https://img.shields.io/badge/Hosted-GitHub-black?style=flat-square&logo=github)](https://github.com)

---

> ⚠️ **DISCLAIMER:** All phishing emails and domains referenced in this project are **fully simulated** and were created **exclusively for cybersecurity awareness, analysis practice, and educational demonstration**. No real malicious activity was conducted. This project is intended solely as a portfolio piece and internship deliverable.

</div>

---

## 📖 Introduction

Phishing remains one of the most prevalent and costly attack vectors in modern cybersecurity. According to industry reports, over **90% of successful data breaches** begin with a phishing email. Despite technological advances in email security, social engineering tactics continue to evolve — making human awareness and analyst vigilance the last line of defense.

This project simulates the end-to-end workflow of a **Security Operations Center (SOC) Analyst** tasked with investigating suspicious emails reported by end users. Three distinct phishing scenarios are examined — covering credential theft, banking fraud, and delivery scam vectors — following a structured methodology used in real-world threat investigation.

The goal is not only to identify threats but to **document findings professionally**, produce actionable intelligence, and demonstrate how organizations can build awareness programs that reduce phishing susceptibility.

---

## 🎯 Project Overview

| Attribute | Details |
|---|---|
| **Project Title** | Phishing Email Detection & Awareness System |
| **Project Type** | SOC Analyst Simulation / Threat Investigation |
| **Task Number** | Task 02 |
| **Internship** | Future Interns — Cyber Security Track |
| **Simulated Cases** | 3 (Microsoft 365, ICICI Bank, DHL Express) |
| **Analysis Techniques** | Header Analysis, URL Analysis, IOC Extraction, Risk Assessment |
| **Documentation Format** | Markdown / GitHub Repository |

---

## 🎖️ Objectives

- Simulate the role of a SOC Analyst investigating reported phishing emails
- Identify and document phishing indicators across multiple attack vectors
- Perform email header authentication analysis (SPF, DKIM, DMARC)
- Analyze suspicious URLs and domains for threat indicators
- Extract and catalogue Indicators of Compromise (IOCs)
- Produce a professional risk assessment matrix for each case
- Generate user-facing awareness material derived from investigation findings
- Demonstrate structured cybersecurity reporting suitable for a professional environment

---

## ✨ Features

- 📧 **3 Fully Investigated Phishing Cases** — covering credential theft, banking fraud, and delivery scams
- 🔍 **Detailed Email Header Analysis** — SPF, DKIM, DMARC verification assessment
- 🌐 **URL & Domain Intelligence** — fake domain identification and red flag analysis
- 📋 **IOC Catalogue** — structured table of all Indicators of Compromise
- 🧮 **Risk Matrix** — severity classification using a four-tier risk model
- 📸 **Evidence Screenshots** — visual proof of each simulated phishing email
- 🛡️ **Security Recommendations** — actionable guidance for users and administrators
- 📊 **Professional Reports** — analyst-grade documentation for each case

---

## 🗂️ Repository Structure

```
FUTURE_CS_02/
│
├── 📄 README.md                          # Project overview and documentation
│
├── 📁 REPORT/                            # Final consolidated investigation report
│
├── 📁 RESOURCES/                         # Supporting technical analysis documents
│   ├── 📄 IOC_Summary.md                 # Consolidated Indicators of Compromise
│   ├── 📄 Risk_Matrix.md                 # Risk severity assessment matrix
│   ├── 📄 Header_Analysis.md             # Email header authentication breakdown
│   └── 📄 URL_Analysis.md                # Suspicious URL and domain analysis
│
├── 📁 SAMPLE_EMAILS/                     # Per-case investigation reports
│   ├── 📄 Email_1_Analysis.md            # CASE-001: Microsoft 365 Phishing
│   ├── 📄 Email_2_Analysis.md            # CASE-002: ICICI Bank KYC Phishing
│   └── 📄 Email_3_Analysis.md            # CASE-003: DHL Delivery Phishing
│
└── 📁 EVIDENCE/                          # Screenshot evidence for each case
    ├── 📁 Email_1/
    │   └── 🖼️ Microsoft365_Phishing.png
    ├── 📁 Email_2/
    │   └── 🖼️ ICICI_KYC_Phishing.png
    ├── 📁 Email_3/
    │   └── 🖼️ DHL_Delivery_Phishing.png
    ├── 📁 Header_Analysis/
    ├── 📁 URL_Analysis/
    └── 📁 Awareness/
```

---

## 🔬 Investigation Methodology

Each phishing case was investigated following a structured five-phase SOC analyst methodology:

```
Phase 1 → Email Triage      : Initial review of sender, subject, and email content
Phase 2 → Header Inspection : Authentication checks (SPF / DKIM / DMARC)
Phase 3 → URL Analysis      : Domain investigation and red flag identification
Phase 4 → IOC Extraction    : Cataloguing all Indicators of Compromise
Phase 5 → Reporting         : Risk scoring, recommendations, and documentation
```

> **Note:** All analysis was performed on simulated email samples in a controlled environment. No live malicious infrastructure was accessed or interacted with.

---

## 📊 Simulated Case Dashboard

| Case ID | Target Brand | Attack Objective | Fake Domain | Severity | Status |
|---|---|---|---|---|---|
| `CASE-001` | Microsoft 365 | Credential Phishing | `microsoft-verification365.com` | 🔴 High | ✅ Confirmed Phishing |
| `CASE-002` | ICICI Bank | Banking Credential Theft | `icici-bank-verification.net` | 🔴 Critical | ✅ Confirmed Phishing |
| `CASE-003` | DHL Express | Delivery Scam / Data Theft | `dhl-shipping-update.info` | 🟠 High | ✅ Confirmed Phishing |

---
## 📸 Investigation Evidence

### CASE-001 — Microsoft 365 Credential Phishing

<p align="center">
<img src="EVIDENCE/Email_1/Microsoft365_Phishing.png" width="900">
</p>

---

### CASE-002 — ICICI Bank KYC Phishing

<p align="center">
<img src="EVIDENCE/Email_2/ICICI_KYC_Phishing.png" width="900">
</p>

---

### CASE-003 — DHL Delivery Phishing

<p align="center">
<img src="EVIDENCE/Email_3/DHL_Delivery_Phishing.png" width="900">
</p>

## 🚩 Key Phishing Indicators

The following social engineering and technical indicators were identified across the three investigated cases:

<details>
<summary><strong>📌 Click to expand — Phishing Indicator Breakdown</strong></summary>

<br>

| Indicator | Description | Cases Affected |
|---|---|---|
| **Fake Sender Domain** | Domain does not match the legitimate brand's official domain | CASE-001, CASE-002, CASE-003 |
| **Brand Impersonation** | Email copies branding, logos, and layout of a trusted organization | CASE-001, CASE-002, CASE-003 |
| **Generic Greeting** | Addressed as "Dear Customer" or "Hello" instead of recipient's name | CASE-001, CASE-002, CASE-003 |
| **Artificial Urgency** | Creates time pressure (e.g., "Act within 12 hours") to bypass rational thinking | CASE-001, CASE-002, CASE-003 |
| **Suspicious CTA Button** | "Verify Now", "Update KYC", "Confirm Address" buttons lead to fake portals | CASE-001, CASE-002, CASE-003 |
| **Social Engineering** | Exploits fear (account suspension, failed delivery, KYC expiry) | CASE-001, CASE-002, CASE-003 |
| **Unusual TLD** | Domains using `.net`, `.info` instead of official `.com` counterparts | CASE-002, CASE-003 |
| **Credential Harvesting** | Fake login/data-entry portals designed to capture sensitive information | CASE-001, CASE-002, CASE-003 |

</details>

---

## 🧬 IOC Summary

> All domains below are **simulated** and do not represent real malicious infrastructure.

| Case ID | Brand Impersonated | Fake Domain | Attack Type | Severity |
|---|---|---|---|---|
| `CASE-001` | Microsoft 365 | `microsoft-verification365.com` | Credential Phishing | 🔴 High |
| `CASE-002` | ICICI Bank | `icici-bank-verification.net` | Banking Phishing | 🔴 Critical |
| `CASE-003` | DHL Express | `dhl-shipping-update.info` | Delivery Phishing | 🟠 High |

**Common IOC Patterns:**
- Fake sender addresses using non-authoritative domains
- Generic greeting strings (`Dear Customer`, `Hello`)
- Urgency strings with time-bounded threats (`12 hours`, `48 hours`)
- Malicious call-to-action (CTA) buttons pointing to fraudulent portals
- Social engineering lures (account suspension, KYC expiry, failed delivery)

---

## 🧮 Risk Matrix Summary

<details>
<summary><strong>📌 Click to expand — Risk Assessment Framework</strong></summary>

<br>

| Risk Level | Severity Label | Description |
|---|---|---|
| 🔴 `CRITICAL` | Immediate Action Required | High-probability credential theft or financial fraud. User data at severe risk. |
| 🔴 `HIGH` | Urgent Review Required | Strong phishing indicators present. User interaction could compromise accounts. |
| 🟠 `MEDIUM` | Verification Needed | Suspicious characteristics detected. Manual verification required before interaction. |
| 🟢 `LOW` | Monitor | No significant phishing indicators. Routine monitoring recommended. |

</details>

| Case | Risk Level | Justification |
|---|---|---|
| CASE-001 — Microsoft 365 | 🔴 High | Targets Microsoft credentials; broad organizational impact potential |
| CASE-002 — ICICI Bank | 🔴 Critical | Targets banking credentials and financial data; potential for direct monetary loss |
| CASE-003 — DHL Express | 🟠 High | Targets personal information and delivery credentials; identity theft risk |

---

## 📬 Email Header Analysis Summary

Email headers provide critical forensic data that reveals the true origin and routing of an email. The following authentication protocols were evaluated for each simulated case:

<details>
<summary><strong>📌 Click to expand — Header Authentication Reference</strong></summary>

<br>

| Protocol | Purpose | Phishing Result |
|---|---|---|
| **SPF** (Sender Policy Framework) | Verifies that the sending mail server is authorized for the claimed domain | ❌ FAIL — Unauthorized sending server detected |
| **DKIM** (DomainKeys Identified Mail) | Validates email integrity via cryptographic signature | ❌ FAIL — Signature absent or invalid |
| **DMARC** (Domain-based Message Authentication) | Enforces combined SPF + DKIM policy | ❌ FAIL — No domain alignment found |
| **Return-Path** | Reveals the actual bounce address (often differs from display address) | ⚠️ Suspicious — Mismatched domain |

</details>

**Key Finding:** All three simulated phishing emails exhibited **SPF FAIL**, **DKIM FAIL**, and **DMARC FAIL** — definitive technical indicators of email spoofing and unauthorized domain usage. A properly configured email gateway would flag or quarantine these messages automatically.

```
Authentication Summary (All Cases):
┌──────────────────────────────────────────┐
│  SPF      →  FAIL   (Unauthorized MTA)   │
│  DKIM     →  FAIL   (No valid signature) │
│  DMARC    →  FAIL   (No domain alignment)│
│  Verdict  →  ⚠️  POTENTIAL PHISHING      │
└──────────────────────────────────────────┘
```

---

## 🌐 URL Analysis Summary

Phishing emails embed malicious URLs crafted to deceive recipients into believing they are navigating to a legitimate site.

| Fake Domain | Legitimate Domain | Deception Technique |
|---|---|---|
| `microsoft-verification365.com` | `microsoft.com` | Keyword stuffing + brand name in subdomain |
| `icici-bank-verification.net` | `icicibank.com` | Hyphenated brand name + suspicious TLD |
| `dhl-shipping-update.info` | `dhl.com` | Action word injection + low-trust TLD |

**URL Red Flags Identified:**

- 🔴 Non-authoritative Top-Level Domains (`.info`, `.net` used to impersonate `.com` brands)
- 🔴 Brand name embedded with hyphens and additional keywords (`-verification`, `-shipping-update`)
- 🔴 Lack of HTTPS or use of self-signed certificates on fake portals
- 🟠 Overly long or complex URL structures designed to obscure the actual domain
- 🟠 Absence of the official brand's subdomain structure (e.g., `login.microsoft.com` vs. `microsoft-verification365.com`)

> **Analyst Recommendation:** Never click links embedded in unsolicited emails. Always navigate directly to the official website by typing the URL manually in your browser.

---

## 🛠️ Tools & Technologies Used

| Tool / Technology | Category | Purpose |
|---|---|---|
| **Markdown** | Documentation | Case write-ups, analysis reports, README |
| **GitHub** | Version Control / Portfolio | Repository hosting and project documentation |
| **VS Code** | Editor | Markdown authoring and project management |
| **Browser DevTools** | URL Analysis | Inspecting link destinations and domain details |
| **Email Header Analysis** | Security Technique | SPF, DKIM, DMARC authentication review |
| **IOC Extraction** | Security Technique | Identifying and cataloguing Indicators of Compromise |
| **Risk Assessment Framework** | Security Technique | Severity classification and threat scoring |
| **Social Engineering Analysis** | Security Technique | Identifying manipulation tactics used in phishing |

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A([📧 Suspicious Email Received]) --> B[Phase 1: Email Triage]
    B --> C{Is the sender\ndomain legitimate?}
    C -- No --> D[🚩 Flag: Fake Sender Domain]
    C -- Yes --> E[Continue Investigation]
    D --> F[Phase 2: Header Analysis]
    E --> F
    F --> G{SPF / DKIM /\nDMARC Result}
    G -- FAIL --> H[🚩 Flag: Authentication Failure]
    G -- PASS --> I[Proceed with Caution]
    H --> J[Phase 3: URL & Domain Analysis]
    I --> J
    J --> K{Suspicious\nURL Detected?}
    K -- Yes --> L[🚩 Flag: Malicious URL]
    K -- No --> M[Low Risk — Monitor]
    L --> N[Phase 4: IOC Extraction]
    N --> O[Document Fake Domain, CTA, Social Engineering Lure]
    O --> P[Phase 5: Risk Assessment]
    P --> Q{Severity Level}
    Q -- Critical --> R[🔴 Immediate Escalation]
    Q -- High --> S[🔴 Urgent Review]
    Q -- Medium --> T[🟠 User Advisory]
    R --> U[📄 Generate Investigation Report]
    S --> U
    T --> U
    U --> V[✅ Case Closed — Documented]
```

---

## 💡 Key Learnings

Through this investigation exercise, the following insights were developed:

1. **Technical authentication failures (SPF/DKIM/DMARC) are definitive signals** — when all three fail simultaneously, the probability of phishing approaches certainty
2. **Domain impersonation follows predictable patterns** — attackers consistently use hyphenated brand names, keyword stuffing, and low-trust TLDs
3. **Social engineering is the most dangerous component** — urgency, fear, and authority are weaponized to override rational decision-making
4. **Generic greetings are a reliable quick-filter** — legitimate transactional emails from banks and services always address the recipient by name
5. **Multi-vector analysis is essential** — no single indicator is conclusive; analysts must triangulate sender, header, URL, and content signals together
6. **Documentation quality directly impacts organizational response** — well-structured reports enable faster triage, escalation, and remediation by security teams

---

## 🛡️ Recommendations

### For End Users
- Never click links or download attachments from unexpected emails — navigate directly to the official website
- Verify the sender's email address carefully, including the domain after the `@` symbol
- Be skeptical of emails creating urgency, fear, or time pressure
- Enable Multi-Factor Authentication (MFA) on all critical accounts — even if credentials are stolen, MFA prevents unauthorized access
- Report suspicious emails to your IT/security team immediately — do not simply delete them

### For Organizations
- Deploy and enforce DMARC with a `reject` policy on all owned domains
- Configure email gateway rules to quarantine messages failing SPF and DKIM checks
- Conduct regular phishing simulation exercises to train employees on recognizing threats
- Implement URL filtering and sandboxing to inspect links before delivery
- Establish a clear, low-friction process for employees to report suspicious emails
- Run periodic security awareness training aligned with current phishing trends

---

## 🏁 Conclusion

This project successfully simulated the end-to-end workflow of a SOC Analyst investigating phishing emails across three distinct attack scenarios. Each case was systematically analyzed using established threat investigation techniques — from initial email triage through header authentication, URL analysis, IOC extraction, and formal risk documentation.

The investigation demonstrated that phishing attacks, regardless of their specific vector (credential theft, banking fraud, delivery scam), follow a consistent pattern of **brand impersonation**, **social engineering**, and **technical authentication evasion**. Understanding these patterns — both at the human and technical level — is foundational to building effective organizational defenses.

The documentation produced in this project reflects the kind of structured, evidence-backed reporting that security teams and stakeholders rely on to make informed decisions about threats, policy, and awareness investment.

---

## 🚀 Future Improvements

- [ ] Integrate automated header parsing using Python scripts for faster IOC extraction
- [ ] Add WHOIS and passive DNS lookups to the URL Analysis workflow
- [ ] Expand the case library to include spear-phishing and vishing (voice phishing) scenarios
- [ ] Build a lightweight phishing awareness quiz derived from the investigation findings
- [ ] Include MITRE ATT&CK framework mappings for each phishing technique identified
- [ ] Add Splunk/SIEM simulated alert dashboards for a more realistic SOC context

---

## 👤 Author

<div align="center">

**Harsh Aghera**
Cyber Security Intern — Future Interns
*Aspiring SOC Analyst | Cybersecurity Enthusiast*

[![GitHub](https://img.shields.io/badge/GitHub-Harshaghera111-181717?style=for-the-badge&logo=github)](https://github.com/Harshaghera111)

</div>

---

## 🏢 Internship Information

| Field | Details |
|---|---|
| **Organization** | Future Interns |
| **Track** | Cyber Security |
| **Task** | Task 02 — Phishing Email Detection & Awareness System |
| **Completion Date** | July 2026 |

---

## 📜 License

This project is licensed under the **MIT License**.

> The phishing email samples, domain names, and scenarios documented in this repository are entirely **simulated** and created for educational purposes only. They do not represent real threats, real organizations, or real individuals. This work must not be used for malicious purposes.

---

<div align="center">

*Built with 🛡️ for cybersecurity awareness and professional development.*

[![Future Interns](https://img.shields.io/badge/Future%20Interns-Cyber%20Security%20Track-blueviolet?style=flat-square)](https://futureinterns.com)
[![Task 02](https://img.shields.io/badge/Task-02%20Complete-brightgreen?style=flat-square)](https://github.com)

</div>
=======
# FUTURE_CS_02
Cyber Security Internship – Task 2: Phishing Email Detection &amp; Awareness System
>>>>>>> 86e588344d05b2bcb4dc02652e398e224da4612b
