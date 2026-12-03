# Lab 05 – Microsoft Entra: Suspicious Sign-in Investigation

**Environment:** Simulated Microsoft Entra ID  
**Role:** IT Support Technician  
**Ticket:** INC-005  
**Priority:** High  
**Status:** IT Support Resolved – Security Follow-up as Required

## 1. Scenario

Daniel Murphy, an employee in the Finance Department, reported receiving an unexpected Microsoft Authenticator notification requesting approval for a sign-in attempt.

Daniel confirmed that he was not attempting to access his account at that time and had rejected the authentication request.

**User Details:**
- **Name:** Daniel Murphy
- **Username:** daniel.murphy@contoso.com
- **Department:** Finance
- **Reported MFA notification:** 3 December 2026, 10:42

The Service Desk received a high-priority ticket requesting an investigation into potentially unauthorised account activity.

## 2. Objective

Investigate potentially suspicious Microsoft Entra sign-in activity, determine whether the user's credentials or account may be compromised, and recommend appropriate measures to protect and restore access.

## 3. Requirements

1. Verify the user's identity and account status.
2. Review recent sign-in activity in Microsoft Entra.
3. Examine authentication results, IP addresses, locations and MFA activity.
4. Identify indicators of suspicious or potentially unauthorised access.
5. Determine whether the incident requires escalation to the security team.
6. Recommend and implement approved account protection measures.
7. Verify that access can be safely restored.
8. Document the investigation, findings and resolution.

## 4. Investigation & Actions Taken

### Step 1 – Initial Account Investigation

The user account was reviewed in the simulated Microsoft Entra environment.

**Findings:**
- Account status: Enabled
- Microsoft 365 licence: Assigned
- MFA: Enabled
- Last successful sign-in: 3 December 2026, 08:15
- Failed sign-ins after 08:15: Four
- Unexpected MFA notification: 10:42

The user confirmed that he had selected **Deny** when the unexpected Microsoft Authenticator notification appeared.

### Step 2 – Sign-in Log Investigation

Recent authentication events were reviewed.

| Time | IP Address | Location | Result |
|---|---|---|---|
| 08:15 | 192.0.2.15 | Ireland | Successful |
| 09:30 | 203.0.113.87 | Germany | Failed |
| 09:34 | 203.0.113.87 | Germany | Failed |
| 10:40 | 203.0.113.87 | Germany | Failed |
| 10:42 | 203.0.113.87 | Germany | MFA denied |

**Findings:**

- Multiple unsuccessful sign-in attempts originated from the same IP address associated with Germany.
- The user had previously signed in successfully from an IP address associated with Ireland.
- The unexpected MFA request was associated with the later sign-in activity.
- The geographic difference was considered suspicious but was not sufficient on its own to confirm malicious activity.

### Step 3 – Authentication Details Investigation

The authentication event recorded at 10:42 was investigated further.

| Field | Result |
|---|---|
| Application | Microsoft 365 |
| IP location | Germany |
| Password authentication | Successful |
| MFA challenge | Sent |
| MFA response | Denied by user |
| Overall sign-in | Failed |

**Findings:**

The successful password authentication indicated that the correct password had been supplied during the suspicious sign-in attempt.

However, the authentication process was not completed because the user denied the MFA request.

The password was therefore treated as potentially compromised.

There was no evidence in the available logs that the suspicious sign-in attempt had resulted in successful account access.

### Step 4 – User Confirmation and Security Escalation

Daniel confirmed that:

- He had not initiated the sign-in attempt at 10:42.
- He had not authorised another person to use his account.
- He had denied the unexpected MFA request.

Based on the available evidence, the issue was escalated to the security team for investigation and account protection.

### Step 5 – Account Protection Measures

After the user's identity was verified and the security team was notified, the following protective measures were approved and performed in the simulation:

1. Temporarily blocked account sign-in to prevent further authentication.
2. Reset the user's password through the approved recovery procedure.
3. Revoked existing sign-in sessions to invalidate revocable authentication sessions.
4. Reviewed registered authentication methods for unknown or unauthorised devices.
5. Reviewed recent successful sign-in activity for indications of unauthorised access.

**Investigation Results:**

| Security Check | Result |
|---|---|
| Temporary sign-in block | Applied |
| Password reset | Completed |
| Existing sign-in sessions | Revoked |
| Registered MFA methods | Only user's recognised device |
| Successful sign-ins from Germany | None identified |
| Suspicious MFA request | Denied |
| Confirmed unauthorised session | None identified |

The account remained temporarily blocked while the security investigation and recovery checks were completed.

### Step 6 – Security Approval and Account Recovery

Following the account protection measures, the security team approved restoring the user's access.

The temporary sign-in block was removed.

Daniel was then asked to authenticate using his new password and complete the Microsoft Authenticator verification.

**Recovery procedure:**

1. Received security team approval to restore access.
2. Removed the temporary sign-in block.
3. Asked the user to sign in using the new password.
4. Verified successful MFA authentication.
5. Confirmed access to Microsoft 365 services.
6. Checked for additional suspicious sign-in attempts during verification.

### Step 7 – Final Verification

| Verification | Result |
|---|---|
| Security team approval | Confirmed |
| Temporary sign-in block | Removed |
| New password authentication | Successful |
| MFA verification | Successful |
| Microsoft 365 access | Working |
| Further suspicious sign-ins during verification | None observed |

The user confirmed that Microsoft 365 access had been restored.

## 5. Evidence

The following evidence was provided during the simulated investigation.

| Evidence | Description |
|---|---|
| E01 | User account enabled with MFA configured |
| E02 | Recent Microsoft Entra sign-in history |
| E03 | Multiple failed sign-in attempts from an IP address associated with Germany |
| E04 | Successful password authentication followed by denied MFA |
| E05 | User confirmation that the MFA request was not initiated or approved |
| E06 | Security escalation and approved account protection actions |
| E07 | Password reset, session revocation and authentication method review |
| E08 | Successful final authentication and Microsoft 365 access verification |

**Evidence limitation:** All evidence was generated within a simulated training environment. The IP addresses used in this exercise belong to documentation ranges and do not represent actual investigated systems. No production Microsoft Entra account was modified.

## 6. Findings & Resolution

### Root Cause Assessment

The investigation identified a suspicious authentication attempt using a valid password, followed by an MFA challenge that was denied by the legitimate user.

This suggested that the user's password may have been compromised.

However, the available evidence did not establish how the password became known to the person initiating the attempt.

No successful unauthorised sign-in was confirmed.

### Resolution

The incident was escalated to the security team, and the following protective measures were implemented:

- Temporary account sign-in restriction
- Password reset
- Revocation of existing sign-in sessions
- Review of registered MFA methods
- Review of successful sign-in activity

After receiving security team approval, the account was re-enabled for sign-in.

The user successfully authenticated with the new password, completed MFA and accessed Microsoft 365.

### Security Considerations

The existing MFA configuration prevented the suspicious authentication attempt from completing.

The user correctly denied an unexpected MFA request.

The account was treated as potentially exposed until the required protection and recovery procedures had been completed.

Session revocation and password reset were used to reduce the risk associated with potentially compromised credentials.

### Final Result

The user's access was successfully restored.

No additional suspicious sign-in attempts were observed during final verification.

**IT Support Ticket Status:** Resolved

**Security Incident Status:** Subject to security team closure and any additional investigation required.

## 7. Skills Practised

- Microsoft Entra ID account investigation
- Sign-in log analysis
- Suspicious authentication detection
- IP address and location analysis
- MFA security investigation
- Identification of potentially compromised credentials
- Account sign-in restrictions
- Password reset procedures
- Session revocation
- Authentication method verification
- Security incident escalation
- Secure account recovery
- IT Support incident documentation

## 8. Lessons Learned

- An unexpected MFA notification can indicate an unauthorised authentication attempt.
- Successful password authentication does not necessarily mean that the entire sign-in process was successful.
- An MFA denial may prevent account access even when the correct password has been supplied.
- Geographic differences in sign-in activity can help identify suspicious behaviour but require additional investigation.
- Potentially compromised credentials should be addressed promptly using approved security procedures.
- Revoking sign-in sessions can help reduce the risk of continued unauthorised access.
- Temporary account restrictions should be removed only after the appropriate security approval.
- Successful authentication and application access should be verified before closing an IT Support ticket.
- A resolved IT Support ticket does not necessarily mean that the broader security investigation is complete.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platform Studied:** Microsoft Entra ID / Microsoft 365  
**Professional Experience Claimed:** None – Practical Training Exercise
