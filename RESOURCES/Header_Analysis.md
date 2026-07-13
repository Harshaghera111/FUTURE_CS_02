# Email Header Analysis

## Overview

Email headers contain technical information about how an email was sent, routed, and authenticated. Security analysts examine email headers to determine whether an email is legitimate or potentially malicious.

---

## Key Header Fields

### Return-Path

Indicates the actual sender's email address. Attackers often use spoofed or suspicious return-path domains.

---

### Received

Shows the route the email followed through mail servers before reaching the recipient.

---

### SPF (Sender Policy Framework)

SPF verifies whether the sending mail server is authorized to send emails on behalf of the claimed domain.

- PASS → Legitimate sending server
- FAIL → Possible spoofing attempt

---

### DKIM (DomainKeys Identified Mail)

DKIM uses digital signatures to verify that the email has not been modified during transmission.

- PASS → Message integrity verified
- FAIL → Possible tampering

---

### DMARC (Domain-based Message Authentication)

DMARC combines SPF and DKIM results to determine how suspicious emails should be handled.

Possible policies:

- none
- quarantine
- reject

---

## Example Security Assessment

| Header | Status |
|---------|--------|
| SPF | Fail |
| DKIM | Fail |
| DMARC | Fail |
| Return-Path | Suspicious |
| Overall Verdict | Potential Phishing |