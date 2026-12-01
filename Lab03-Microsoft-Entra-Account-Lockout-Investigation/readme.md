# Lab 03 – Microsoft Entra Account Lockout Investigation

**Environment:** Simulated Microsoft Entra ID  
**Role:** IT Support Technician  
**Ticket:** INC-003  
**Priority:** Medium  
**Status:** Resolved – Closed

## 1. Scenario

Michael Brown, an employee in the Operations Department, reported that he could not sign in to his Microsoft 365 account.

He had successfully accessed Microsoft 365 the previous day, but his authentication attempts were failing the following morning.

The Service Desk received a ticket requesting an investigation into the authentication failure.

## 2. Objective

Investigate the Microsoft Entra authentication failure, identify the most likely root cause, and restore the user's access without weakening the organisation's security controls.

## 3. Requirements

1. Verify the affected user's account status.
2. Investigate Microsoft Entra sign-in logs.
3. Identify relevant error codes and authentication failures.
4. Determine whether account lockout or another authentication issue is responsible.
5. Recommend appropriate troubleshooting and recovery actions.
6. Verify that access has been restored.
7. Document the investigation, findings and supporting evidence.

## 4. Investigation & Actions Taken

### Step 1 – Initial Investigation

The following initial checks were performed:

- Reviewed the user's last successful sign-in.
- Asked whether the user had experienced previous errors or unusual activity.
- Checked whether other employees were experiencing similar problems.

**Findings:**

- Account status: Enabled
- Microsoft 365 licence: Assigned
- Last successful sign-in: 30 November 2026, 17:20
- Failed sign-in attempts: 8
- Password last changed: 15 November 2026

No other employees had reported similar issues.

### Step 2 – Device Troubleshooting

The user was asked to attempt authentication from another device.

**Results:**

- Company laptop: Sign-in failed.
- Personal smartphone: Sign-in failed.

The user received the following error message:

"Your account is temporarily locked to prevent unauthorized use. Try again later."

This indicated that the issue was not limited to the company laptop.

### Step 3 – Sign-in Log Investigation

Microsoft Entra sign-in logs were reviewed.

| Time | Status | Error Code |
|---|---|---|
| 08:05 | Failed | AADSTS50126 |
| 08:07 | Failed | AADSTS50126 |
| 08:10 | Failed | AADSTS50126 |
| 08:14 | Failed | AADSTS50053 |
| 08:18 | Failed | AADSTS50053 |
| 08:21 | Failed | AADSTS50053 |
| 08:25 | Failed | AADSTS50053 |
| 08:32 | Failed | AADSTS50053 |

**Error analysis:**

- **AADSTS50126:** Invalid username or password.
- **AADSTS50053:** Authentication blocked due to account lockout or potentially malicious activity.

The change in error codes suggested that repeated authentication failures had been followed by a temporary account lockout.

### Step 4 – Authentication Source Investigation

The simulated sign-in records showed repeated failures from the same IP address.

**IP Address:** 203.0.113.45  
**Location:** Ireland

The user confirmed that he was working from the office during the reported period.

No suspicious sign-in locations were identified in the available records.

### Step 5 – User Interview

During further investigation, the user explained that he had recently changed his password on another device.

He also reported that Microsoft Outlook on his company laptop had repeatedly requested authentication.

**Finding:**

Outlook was still attempting authentication using outdated credentials.

These repeated attempts were identified as the probable cause of the temporary Smart Lockout.

### Step 6 – Recovery Actions

The following recovery steps were performed in the simulation:

1. Stopped the repeated automatic authentication attempts from Outlook.
2. Allowed the temporary Smart Lockout period to expire.
3. Asked the user to authenticate using his current password.
4. Verified successful access to Microsoft 365 services.
5. Confirmed that Outlook was functioning correctly.
6. Checked that no additional failed authentication attempts were recorded.

Smart Lockout was not disabled because it is an important account security mechanism.

## 5. Evidence

The following evidence was provided during the simulated investigation:

| Evidence | Description |
|---|---|
| E01 | User account enabled and Microsoft 365 licence assigned |
| E02 | Eight failed sign-in attempts |
| E03 | AADSTS50126 and AADSTS50053 authentication errors |
| E04 | Authentication attempts associated with IP address 203.0.113.45 |
| E05 | User confirmation of a recent password change and repeated Outlook authentication prompts |
| E06 | Successful sign-in and Microsoft 365 access after recovery |

**Note:** All evidence was generated for training purposes. The IP address is a documentation address, not a real investigated endpoint. No changes were made to a production Microsoft Entra tenant.

## 6. Findings & Resolution

### Root Cause

The most likely cause was repeated authentication attempts using outdated credentials stored or used by Microsoft Outlook after a password change.

These attempts likely contributed to Microsoft Entra Smart Lockout temporarily blocking authentication.

### Resolution

Automatic authentication attempts using outdated credentials were stopped.

After the temporary lockout expired, the user successfully authenticated with the current password.

Microsoft 365 and Outlook access were restored.

### Final Verification

- Account enabled: Confirmed
- Sign-in with current password: Successful
- Microsoft 365 access: Successful
- Outlook access: Successful
- Additional failed attempts: None observed
- User confirmation: Received

**Final Ticket Status: Resolved – Closed**

## 7. Skills Practised

- Microsoft Entra ID account investigation
- Microsoft 365 authentication troubleshooting
- Sign-in log analysis
- Authentication error interpretation
- Smart Lockout investigation
- Troubleshooting across multiple devices
- Identifying outdated authentication credentials
- Secure account recovery
- IT Support communication
- Incident documentation

## 8. Lessons Learned

- Account lockout can be triggered by repeated unsuccessful authentication attempts.
- Authentication errors should be investigated before attempting password resets.
- Applications using outdated credentials may contribute to repeated sign-in failures.
- Smart Lockout should not be disabled simply to restore access for one user.
- Successful recovery requires verification of both account access and application functionality.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platform Studied:** Microsoft Entra ID / Microsoft 365  
**Professional Experience Claimed:** None – Practical Training Exercise
