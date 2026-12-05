# Lab 06 – Microsoft Entra: Conditional Access Troubleshooting

**Environment:** Simulated Microsoft Entra ID / Microsoft 365  
**Role:** IT Support Technician  
**Ticket:** INC-006  
**Priority:** Medium  
**Status:** Resolved – Closed

## 1. Scenario

Laura Bennett, an employee in the Finance Department, reported that she could access Microsoft 365 from her company laptop but was unable to sign in from her personal laptop at home.

She received an access-blocked error despite entering her password and completing multifactor authentication (MFA).

Laura needed access to Microsoft 365 to complete a financial report that evening.

**User Details:**
- **Name:** Laura Bennett
- **Username:** laura.bennett@contoso.com
- **Department:** Finance
- **Affected device:** Personal laptop

## 2. Objective

Investigate why Microsoft 365 access was successful from one device but blocked from another, identify the cause and recommend a secure resolution without weakening organisational security policies.

## 3. Requirements

1. Verify the user's account status and Microsoft 365 licence.
2. Investigate successful and failed sign-in attempts.
3. Review Microsoft Entra sign-in logs.
4. Identify whether Conditional Access policies are affecting authentication.
5. Determine whether the access restriction is intentional or caused by a configuration issue.
6. Recommend a secure solution without unnecessarily modifying security policies.
7. Verify the outcome and document the investigation.

## 4. Investigation & Actions Taken

### Step 1 – Initial Investigation

The user was contacted to clarify the issue and determine whether the personal laptop had previously been used to access Microsoft 365.

The following checks were performed:

- Reviewed previous successful authentication from the company laptop.
- Verified the user's account status and licence assignment.
- Investigated whether the personal device was registered or authorised to access company resources.

**Findings:**

| Property | Result |
|---|---|
| Account status | Enabled |
| Microsoft 365 licence | Assigned |
| MFA | Enabled |
| Company laptop | Microsoft Entra joined |
| Personal laptop | Not registered in Entra |
| Previous personal laptop access | Never used |

### Step 2 – Sign-in Log Investigation

The Microsoft Entra sign-in logs were reviewed to compare successful and failed authentication attempts.

| Device | Time | Sign-in Result |
|---|---|---|
| Company laptop | 09:15 | Successful |
| Personal laptop | 18:20 | Failed |

Laura confirmed that she had entered her password and successfully completed MFA on the personal laptop.

The authentication failure therefore required investigation beyond password and MFA validation.

### Step 3 – Conditional Access Investigation

The failed sign-in event was examined.

| Field | Result |
|---|---|
| Password authentication | Successful |
| MFA | Successful |
| Error code | AADSTS53003 |
| Conditional Access status | Failure |
| Applied policy | CA-Require-Compliant-Device |
| Device compliance | Not compliant |
| Overall sign-in | Blocked |

**Findings:**

The user's password and MFA authentication were successful.

However, access was blocked by the Conditional Access policy `CA-Require-Compliant-Device`.

The policy required devices accessing Finance resources to meet the organisation's device compliance requirements.

The personal laptop did not meet these requirements.

### Step 4 – Root Cause Identification

The investigation confirmed that the user's account was active and that her Microsoft 365 licence was correctly assigned.

The issue was not caused by incorrect credentials or an MFA failure.

**Root Cause:**

The personal laptop was not compliant with the organisation's device security requirements.

Microsoft Entra Conditional Access blocked the sign-in according to the existing security policy.

The restriction was functioning as intended.

### Step 5 – Recommended Resolution

The following recommendations were provided:

1. Continue using the company-managed laptop, which meets the required compliance conditions.
2. Do not disable or modify the Conditional Access policy to accommodate an individual access request.
3. If access from a personal device is required, submit a formal request through the appropriate company approval process.
4. Refer any requested exception or alternative device-access arrangement to the IT/Security team for assessment and approval.

No changes to the existing Conditional Access policy were required.

### Step 6 – Final Verification

The available verification results were reviewed.

| Verification | Result |
|---|---|
| Account enabled | Confirmed |
| Microsoft 365 licence | Assigned |
| Company laptop access | Successful |
| Personal laptop access | Blocked as designed |
| Conditional Access policy | Functioning as intended |
| Security policy modifications | None |

The investigation established that access remained available through the compliant company laptop.

No further technical remediation was required for the existing access configuration.

## 5. Evidence

The following evidence was provided during the simulated investigation.

| Evidence | Description |
|---|---|
| E01 | User account enabled with a Microsoft 365 licence |
| E02 | Company laptop registered as Microsoft Entra joined |
| E03 | Personal laptop not registered in Microsoft Entra |
| E04 | Successful Microsoft 365 sign-in from the company laptop |
| E05 | Failed sign-in from the personal laptop |
| E06 | AADSTS53003 error and Conditional Access failure |
| E07 | CA-Require-Compliant-Device policy identified as the access restriction |
| E08 | Final verification showing the company laptop remained accessible |

**Evidence limitation:** The investigation was performed using simulated Microsoft Entra data. No production tenant, user account, device configuration or Conditional Access policy was modified.

## 6. Findings & Resolution

### Root Cause

Microsoft 365 access from the personal laptop was blocked because the device did not satisfy the Conditional Access policy requiring a compliant device for Finance resources.

The password and MFA authentication were successful, but the device compliance condition was not met.

### Resolution

The existing Conditional Access policy was retained without modification.

The user was advised to use the compliant company-managed laptop for accessing Microsoft 365.

Any requirement to access company resources from a personal device would need to follow the organisation's formal IT/Security approval process.

### Security Considerations

The Conditional Access policy was functioning as designed and protecting Finance resources against access from non-compliant devices.

Disabling or weakening the policy was unnecessary.

Maintaining the device compliance requirement supported the organisation's access security controls.

### Final Result

The root cause of the failed sign-in was identified.

The user's company laptop remained able to access Microsoft 365, while access from the non-compliant personal laptop remained restricted.

**Final Ticket Status:** Resolved – Closed

## 7. Skills Practised

- Microsoft Entra ID account investigation
- Microsoft 365 sign-in troubleshooting
- Authentication log analysis
- Conditional Access policy investigation
- AADSTS53003 error interpretation
- Device registration and compliance analysis
- Differentiating authentication success from access authorisation
- Secure access recommendations
- IT/Security escalation awareness
- IT Support incident documentation

## 8. Lessons Learned

- Successful password authentication and MFA do not automatically guarantee access to company resources.
- Conditional Access evaluates additional conditions, including device compliance.
- A device can be blocked even when the user has valid credentials.
- Microsoft Entra sign-in logs provide information about which Conditional Access policies affect authentication.
- Security policies should not be disabled simply to resolve an individual user's access request.
- Access restrictions functioning as designed do not necessarily represent a system fault.
- Requests for exceptions should follow approved organisational procedures.
- A secure alternative should be considered before modifying existing access controls.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platform Studied:** Microsoft Entra ID / Microsoft 365  
**Professional Experience Claimed:** None – Practical Training Exercise
