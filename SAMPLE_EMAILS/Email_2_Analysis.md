# CASE-002: ICICI Bank KYC Phishing Analysis

## Case Information

| Field | Details |
|-------|---------|
| Case ID | CASE-002 |
| Email Type | Banking Phishing |
| Target Brand | ICICI Bank |
| Severity | Critical |
| Status | Confirmed Phishing |

---

## Email Summary

The email impersonates ICICI Bank and claims that the recipient's KYC has expired. It instructs the user to update KYC details immediately through a fraudulent website. The primary objective of the attacker is to steal banking credentials and sensitive financial information.

---

## Email Details

| Attribute | Value |
|-----------|-------|
| Sender Name | ICICI Bank Support |
| Sender Address | support@icici-bank-verification.net |
| Subject | Your KYC Has Expired – Update Now to Continue Banking |
| Greeting | Dear Customer |
| Attack Type | Banking Credential Theft |

---

## Phishing Indicators

### 1. Fake Sender Domain

The sender uses **icici-bank-verification.net** instead of the official **icicibank.com** domain.

**Risk:** Critical

---

### 2. Generic Greeting

The email begins with **"Dear Customer"** instead of addressing the recipient by name.

**Risk:** Medium

---

### 3. Urgency

The email claims the account will be restricted within **12 hours** if the user does not act immediately.

**Risk:** High

---

### 4. Fraudulent KYC Update Button

The "Update KYC Now" button is intended to redirect victims to a fake banking portal where confidential information can be stolen.

**Risk:** Critical

---

### 5. Brand Impersonation

The email copies ICICI Bank branding and layout to appear authentic and gain the recipient's trust.

**Risk:** High

---

## Indicators of Compromise (IOCs)

| IOC Type | Value |
|----------|-------|
| Fake Domain | icici-bank-verification.net |
| Brand Impersonated | ICICI Bank |
| Social Engineering | KYC Expiry |
| Financial Credential Theft | Yes |
| Urgency | 12 Hours |

---

## Potential Impact

Victims who submit banking credentials or personal information may experience unauthorized account access, financial fraud, identity theft, and monetary loss.

---

## Risk Assessment

Overall Risk Level: 🔴 Critical

The email combines brand impersonation, urgency, and financial fear tactics to convince victims to reveal sensitive banking information.

---

## Recommendations

- Do not click the KYC update button.
- Access ICICI Bank services only through the official website or mobile application.
- Verify any KYC requests directly with the bank.
- Report suspicious emails immediately.
- Enable transaction alerts and Multi-Factor Authentication where available.

---

## Final Verdict

**Confirmed Banking Phishing Email**

This email is a simulated phishing example created for cybersecurity awareness and training purposes.