# CASE-003: DHL Delivery Phishing Analysis

## Case Information

| Field | Details |
|-------|---------|
| Case ID | CASE-003 |
| Email Type | Delivery Phishing |
| Target Brand | DHL Express |
| Severity | High |
| Status | Confirmed Phishing |

---

## Email Summary

The email impersonates DHL Express and falsely claims that a package delivery has failed due to an incorrect delivery address. It instructs the recipient to confirm their address through a fraudulent website. The attack is designed to trick users into revealing personal information or credentials.

---

## Email Details

| Attribute | Value |
|-----------|-------|
| Sender Name | DHL Express |
| Sender Address | tracking@dhl-shipping-update.info |
| Subject | Package Delivery Failed – Confirm Your Address |
| Greeting | Hello |
| Attack Type | Delivery Scam / Credential Phishing |

---

## Phishing Indicators

### 1. Fake Sender Domain

The sender uses **dhl-shipping-update.info** instead of DHL's official domain.

**Risk:** High

---

### 2. Unexpected Delivery Notification

The email claims a package delivery failed even though the recipient may not be expecting a shipment. Attackers commonly exploit curiosity and urgency.

**Risk:** Medium

---

### 3. Suspicious Confirmation Button

The **"Confirm My Address"** button is intended to redirect users to a fake website designed to collect personal information or credentials.

**Risk:** Critical

---

### 4. Artificial Urgency

The email states that the package will be returned within **48 hours** unless immediate action is taken.

**Risk:** High

---

### 5. Brand Impersonation

The email copies DHL's branding, colors, and layout to appear trustworthy and convince recipients that it is an official delivery notification.

**Risk:** High

---

## Indicators of Compromise (IOCs)

| IOC Type | Value |
|----------|-------|
| Fake Domain | dhl-shipping-update.info |
| Brand Impersonated | DHL Express |
| Social Engineering | Delivery Failure |
| Credential/Data Theft | Possible |
| Urgency | 48 Hours |

---

## Potential Impact

Victims may disclose personal information, delivery details, account credentials, or payment information through a fraudulent website. This information can be used for identity theft, financial fraud, or further phishing attacks.

---

## Risk Assessment

Overall Risk Level: 🔴 High

The email combines brand impersonation, urgency, and social engineering techniques to manipulate recipients into clicking a malicious confirmation link.

---

## Recommendations

- Do not click the "Confirm My Address" button.
- Verify shipment status using the official DHL website or mobile application.
- Ignore unexpected delivery notifications if you are not expecting a package.
- Report suspicious emails to your organization's security team.
- Delete the email after reporting it.

---

## Final Verdict

**Confirmed Delivery Phishing Email**

This email is a simulated phishing example created for cybersecurity awareness and training purposes.