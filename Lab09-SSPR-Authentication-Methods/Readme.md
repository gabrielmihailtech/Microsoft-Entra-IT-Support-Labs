# Lab 09 – Microsoft Entra: SSPR & Authentication Methods

**Environment:** Simulated Microsoft Entra ID / Hybrid Active Directory  
**Role:** IT Support Technician  
**Ticket:** INC-009  
**Priority:** Medium  
**Status:** User Access Restored – Infrastructure Follow-up Required

## 1. Scenario

Sophie Turner, an employee in the Human Resources Department, reported that she had forgotten her Microsoft 365 password.

She attempted to recover her account using the Self-Service Password Reset (SSPR) feature but could not complete the process.

Sophie required access to Outlook and SharePoint to continue her work.

**User Details:**
- **Name:** Sophie Turner
- **Username:** sophie.turner@contoso.com
- **Department:** Human Resources

## 2. Objective

Investigate the failed Microsoft Entra Self-Service Password Reset process, identify the underlying problem and recommend a secure method to restore user access.

## 3. Requirements

1. Verify the user's identity and account status.
2. Investigate the account recovery failure.
3. Review registered authentication and recovery methods.
4. Verify that SSPR is enabled and correctly configured.
5. Identify the reason for the failed password reset.
6. Escalate technical issues to the appropriate support team.
7. Recommend a secure alternative recovery procedure.
8. Verify restored access and document the investigation.

## 4. Investigation & Actions Taken

### Step 1 – Initial Account Investigation

The user's identity was verified according to the simulated company's security procedures.

The Microsoft Entra account was reviewed.

| Property | Result |
|---|---|
| Identity verification | Successful |
| Account status | Enabled |
| User type | Member |
| Microsoft 365 licence | Assigned |
| SSPR policy | Enabled for all users |
| SSPR registration | Completed |
| Last successful sign-in | Previous day, 16:45 |

The account was active and included in the organisation's SSPR configuration.

### Step 2 – Authentication Method Investigation

The registered recovery methods were reviewed.

| Recovery Method | Status |
|---|---|
| Recovery email | Registered and accessible |
| Mobile phone | Registered |
| Required verification methods | Two |
| Email verification | Successful |
| Phone verification | Successful |
| Password reset | Failed |

Both identity verification methods worked correctly.

The issue occurred after successful verification, during the password reset operation.

### Step 3 – SSPR Audit Log Investigation

The simulated password reset audit record was investigated.

| Field | Result |
|---|---|
| User verification | Successful |
| Password reset request | Failed |
| Account source | On-premises Active Directory |
| Synchronisation | Microsoft Entra Connect |
| Error | Password writeback failed |
| Failure details | Unable to write new password to on-premises directory |

**Finding:**

The problem was not caused by missing recovery methods or unsuccessful identity verification.

The reset operation failed while attempting to write the new password to the on-premises Active Directory environment.

### Step 4 – Technical Escalation

The incident was escalated to the Server & Active Directory team.

The infrastructure team investigated the hybrid identity configuration.

**Results:**

- Microsoft Entra Connect synchronisation was operational.
- A Password Writeback error was detected.
- Authorised administrators could reset passwords directly in on-premises Active Directory.
- The user remained unable to access Microsoft 365 until a successful password recovery procedure was completed.

The Password Writeback issue required further infrastructure investigation.

### Step 5 – Alternative Recovery Procedure

Because the user required urgent access, an alternative recovery method was evaluated.

Creating a replacement user account was considered unnecessary because it could introduce additional licensing, permission and data-access complications.

The approved recovery approach was to reset the existing account password directly in on-premises Active Directory.

In the simulation:

1. The user's identity was confirmed.
2. The Server & Active Directory team performed an authorised password reset.
3. The new password was made available to the user through an approved secure procedure.
4. The hybrid authentication process was verified.
5. Sophie tested access to Microsoft 365 services.

### Step 6 – Final Verification

| Verification | Result |
|---|---|
| On-premises AD password reset | Successful |
| Microsoft 365 authentication | Successful |
| Outlook access | Successful |
| SharePoint access | Successful |
| User access | Restored |
| Password Writeback issue | Still under investigation |

The user regained access to the required Microsoft 365 services.

The underlying Password Writeback issue remained assigned to the infrastructure team for further investigation.

## 5. Evidence

The following evidence was supplied during the simulated exercise.

| Evidence | Description |
|---|---|
| E01 | User account enabled with a Microsoft 365 licence |
| E02 | SSPR enabled and user registration completed |
| E03 | Registered email and mobile recovery methods |
| E04 | Successful email and phone verification |
| E05 | Failed SSPR password reset operation |
| E06 | Password Writeback failure in the simulated audit log |
| E07 | Server & Active Directory investigation results |
| E08 | Successful recovery through an authorised on-premises password reset |
| E09 | Microsoft 365, Outlook and SharePoint access verification |

**Evidence limitation:** All evidence was generated within a simulated training environment. No live Microsoft Entra tenant or on-premises Active Directory environment was modified.

## 6. Findings & Resolution

### Root Cause

The immediate cause of the failed self-service password reset was a Password Writeback failure between Microsoft Entra and the organisation's on-premises Active Directory environment.

The available evidence did not establish the underlying technical cause of the Password Writeback service error.

### Resolution

The problem was escalated to the Server & Active Directory team.

An authorised password reset was performed directly in on-premises Active Directory, and the user's access was successfully restored.

The underlying Password Writeback issue was not resolved as part of this user recovery exercise.

### Security Considerations

- Identity verification was completed before password recovery.
- The organisation-wide SSPR configuration was not disabled or modified.
- Registered authentication methods were retained because they were functioning correctly.
- Password recovery was performed by an authorised administrative team.
- The existing user account was preserved instead of creating an unnecessary replacement.

### Final Result

Sophie successfully authenticated to Microsoft 365 and regained access to Outlook and SharePoint.

**User Support Ticket:** Resolved  
**Infrastructure Issue:** Password Writeback investigation remains open.

## 7. Skills Practised

- Microsoft Entra user account investigation
- Self-Service Password Reset troubleshooting
- Authentication and recovery method verification
- SSPR audit log analysis
- Hybrid identity troubleshooting
- Microsoft Entra Connect fundamentals
- Password Writeback error identification
- Active Directory escalation procedures
- Alternative password recovery planning
- Microsoft 365 access verification
- IT Support incident documentation

## 8. Lessons Learned

- Successful identity verification does not guarantee that a password reset will complete.
- SSPR can depend on additional infrastructure when accounts originate from on-premises Active Directory.
- Password Writeback allows supported cloud password reset operations to update passwords in on-premises Active Directory.
- Authentication and password reset errors should be investigated through the relevant logs before making configuration changes.
- Organisation-wide security settings should not be disabled to resolve an isolated user incident without evidence and approval.
- A password reset performed directly by an authorised on-premises AD administrator can provide an alternative recovery path in supported hybrid configurations.
- Restoring user access and resolving the underlying infrastructure fault are separate objectives.
- An IT Support ticket may be resolved while an associated infrastructure investigation remains open.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platforms Studied:** Microsoft Entra ID / Microsoft 365 / Active Directory  
**Professional Experience Claimed:** None – Practical Training Exercise
