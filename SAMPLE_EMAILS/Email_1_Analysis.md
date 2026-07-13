# CASE-001: Microsoft 365 Credential Phishing Analysis

## Case Information

| Field | Details |
|-------|---------|
| Case ID | CASE-001 |
| Email Type | Credential Phishing |
| Target Brand | Microsoft 365 |
| Severity | High |
| Status | Confirmed Phishing |

---

## Email Summary

The email impersonates Microsoft Security and claims that unusual login activity has been detected on the recipient's Microsoft 365 account. It pressures the user to verify their account within 24 hours by clicking a verification button. The objective of the attacker is to steal Microsoft account credentials.

---

## Email Details

| Attribute | Value |
|-----------|-------|
| Sender Name | Microsoft Security |
| Sender Address | security@microsoft-verification365.com |
| Subject | Immediate Action Required: Verify Your Microsoft 365 Account |
| Greeting | Dear User |
| Attack Type | Credential Harvesting |

---

## Phishing Indicators

### 1. Spoofed Sender Domain

The sender uses **microsoft-verification365.com** instead of the legitimate **microsoft.com** domain. This is a classic domain impersonation technique.

**Risk:** High

---

### 2. Generic Greeting

The email begins with **"Dear User"** instead of addressing the recipient by name.

**Risk:** Medium

---

### 3. Sense of Urgency

The email warns that the account will be suspended within **24 hours** if immediate action is not taken.

**Risk:** High

---

### 4. Suspicious Call-to-Action

The "Verify My Account" button encourages users to visit a fraudulent login page designed to capture Microsoft credentials.

**Risk:** Critical

---

### 5. Social Engineering

The attacker attempts to create fear by claiming unusual login activity and potential account suspension.

**Risk:** High

---

## Indicators of Compromise (IOCs)

| IOC Type | Value |
|----------|-------|
| Fake Domain | microsoft-verification365.com |
| Brand Impersonated | Microsoft |
| Social Engineering | Account Suspension |
| Credential Theft | Yes |
| Urgency | 24 Hours |

---

## Potential Impact

If a victim clicks the malicious button and enters credentials, attackers may gain unauthorized access to the Microsoft account, Outlook mailbox, OneDrive files, Microsoft Teams, and other Microsoft 365 services.

---

## Risk Assessment

Overall Risk Level: 🔴 High

The email exhibits multiple phishing characteristics including brand impersonation, urgency, generic greeting, and a malicious verification request.

---

## Recommendations

- Do not click the verification button.
- Verify account notifications through the official Microsoft website.
- Report the email to the security team.
- Block the sender.
- Enable Multi-Factor Authentication (MFA).

---

## Final Verdict

**Confirmed Credential Phishing Email**

This email is a simulated phishing example created for cybersecurity awareness and training purposes.