# Lab 12 – Microsoft Entra: Advanced Identity Troubleshooting

**Environment:** Simulated Microsoft Entra ID / Microsoft 365  
**Role:** IT Support Technician  
**Ticket:** INC-012  
**Priority:** High  
**Status:** Resolved – Closed

## 1. Scenario

Mark Thompson, an employee in the Finance Department, reported intermittent problems accessing Microsoft 365 services.

Outlook worked intermittently, Teams repeatedly requested authentication, and SharePoint was accessible from his company laptop but not from another device.

Mark confirmed that the services had worked normally the previous day and that he had not changed his password or installed new software.

**User Details:**
- **Name:** Mark Thompson
- **Username:** mark.thompson@contoso.com
- **Department:** Finance
- **Business impact:** Unable to reliably access Microsoft 365 services while preparing an urgent financial report.

## 2. Objective

Investigate multiple Microsoft 365 access failures, identify their causes, and recommend appropriate recovery actions while maintaining the organisation's security controls.

## 3. Initial Investigation

The user's identity was verified, and the Microsoft Entra account was reviewed.

The investigation covered account status, assigned licences, group memberships, recent authentication attempts and IP addresses.

| Property | Result |
|---|---|
| Identity verification | Successful |
| Account | Enabled |
| Microsoft 365 licence | Business Standard |
| Security groups | SG-Finance-Read, SG-Finance-Reporting |
| Last successful sign-in | 14 December 2026, 08:10 |
| Password last changed | 28 November 2026 |

The account was active and had an assigned Microsoft 365 licence.

## 4. Sign-in Log Investigation

The following authentication events were reviewed.

| Time | Application | Device | IP Address | Result |
|---|---|---|---|---|
| 08:10 | Outlook | Office laptop | 192.0.2.40 | Success |
| 08:32 | Teams | Office laptop | 192.0.2.40 | Failure |
| 08:45 | Teams | Office laptop | 192.0.2.40 | Failure |
| 09:05 | SharePoint | Office laptop | 192.0.2.40 | Success |
| 09:20 | SharePoint | Other device | 198.51.100.22 | Failure |
| 09:35 | Outlook | Office laptop | 192.0.2.40 | Success |

The investigation identified two separate issues requiring further analysis.

The Teams failures occurred on the company laptop, while the SharePoint failure involved another device and IP address.

## 5. Teams Investigation

The Teams service configuration and authentication details were reviewed.

### Service Checks

| Check | Result |
|---|---|
| Microsoft 365 Business Standard | Active |
| Teams service plan | Enabled |
| Teams account access | Allowed |
| Teams service health | No reported incidents |
| Office laptop | Company-managed |

### Authentication Details

| Field | Result |
|---|---|
| Password authentication | Successful |
| MFA requirement | Required |
| MFA result | Not completed |
| Error code | AADSTS50076 |
| Overall sign-in | Failed |

**Finding:**

Teams required multifactor authentication, but the authentication process was not completed successfully.

The error code was consistent with an MFA requirement. The simulated authentication details established that the MFA challenge had not been completed.

### User Confirmation

Mark confirmed that he received Microsoft Authenticator notifications, but the requests had expired before he could approve them.

Two authentication attempts were affected.

The investigation confirmed:

- Microsoft Authenticator was registered on Mark's current phone.
- The MFA notifications were delivered.
- The challenges expired before approval.
- The user had not completed the required MFA verification.

### Recommended Action

Mark was instructed to initiate a new Teams sign-in and approve the Microsoft Authenticator request promptly.

No password reset or change to the existing MFA policy was required.

## 6. SharePoint Investigation

The SharePoint sign-in failure was investigated separately.

### Authentication Details

| Field | Result |
|---|---|
| IP location | Ireland |
| Device | Personal laptop |
| Password authentication | Successful |
| MFA | Successful |
| Conditional Access | Failure |
| Error code | AADSTS53003 |
| Device compliance | Not compliant |

The IP address differed from the company laptop's address, but the available evidence did not establish suspicious activity.

The device was identified as Mark's personal laptop.

### Conditional Access Review

| Check | Result |
|---|---|
| Policy | CA-Finance-Require-Compliant-Device |
| Policy status | Enabled |
| Personal laptop compliant | No |
| Personal device exception | None approved |
| Company laptop compliant | Yes |

**Finding:**

SharePoint access was blocked because the personal laptop did not meet the company's device compliance requirements.

The restriction was functioning as intended.

### Recommended Action

Mark was advised to access SharePoint using his compliant company laptop.

The Conditional Access policy was retained without modification.

No exception was requested or approved for the personal laptop.

## 7. Corrective Actions and Final Verification

Following the investigation, Mark attempted a new Teams sign-in.

He completed the Microsoft Authenticator challenge before it expired.

The simulated verification produced the following results.

| Verification | Result |
|---|---|
| Outlook – Company laptop | Working |
| Teams MFA challenge | Completed successfully |
| Teams access | Working |
| SharePoint – Company laptop | Working |
| SharePoint – Personal laptop | Blocked as designed |
| Conditional Access policy | Unchanged |

The required Microsoft 365 services were accessible from the company laptop.

The personal laptop restriction remained in place in accordance with company security policy.

## 8. Evidence

The following evidence was provided during the simulated investigation.

| Evidence | Description |
|---|---|
| E01 | User account enabled with assigned licence and Finance group memberships |
| E02 | Microsoft 365 sign-in history showing successful and failed authentication events |
| E03 | Teams service plan enabled and no reported service incident |
| E04 | Teams AADSTS50076 error with incomplete MFA authentication |
| E05 | User confirmation that Microsoft Authenticator requests expired |
| E06 | SharePoint AADSTS53003 error from the personal laptop |
| E07 | Conditional Access policy requiring a compliant device |
| E08 | Successful Teams access following completion of MFA |
| E09 | Successful SharePoint access from the company laptop |
| E10 | Personal laptop blocked as expected under the existing policy |

**Evidence limitation:** All evidence was generated within a simulated Microsoft Entra environment. The IP addresses belong to documentation ranges. No live tenant, user account, MFA setting or Conditional Access policy was modified.

## 9. Findings & Resolution

### Root Cause – Teams

The Teams sign-in failures were associated with MFA challenges that expired before the user completed authentication.

The account and Teams service configuration were valid.

### Root Cause – SharePoint

SharePoint access from the personal laptop was blocked by the Conditional Access policy `CA-Finance-Require-Compliant-Device`.

The personal laptop did not satisfy the organisation's device compliance requirements.

### Resolution

A new Teams sign-in was initiated, and the user successfully completed MFA.

Mark was advised to use the compliant company laptop for SharePoint access.

No changes to Conditional Access, licence assignments or user permissions were required.

### Final Result

The required Microsoft 365 services were accessible from the company laptop.

The personal laptop remained blocked as designed.

**Final Ticket Status: Resolved – Closed**

## 10. Skills Practised

- Microsoft Entra account investigation
- Microsoft 365 licence and service verification
- Sign-in log analysis
- MFA troubleshooting
- Authentication error interpretation
- Conditional Access investigation
- Device compliance evaluation
- Multiple-issue troubleshooting
- Differentiating authentication failures from policy-based access restrictions
- IT Support incident documentation

## 11. Lessons Learned

- Multiple Microsoft 365 access failures do not necessarily share the same root cause.
- Successful access to one Microsoft 365 service does not guarantee successful authentication to every other service.
- MFA requests can expire before authentication is completed.
- Authentication errors should be investigated using sign-in details rather than error codes alone.
- Different IP addresses do not automatically indicate suspicious activity.
- Conditional Access can block a device despite successful password and MFA authentication.
- Security policies should not be weakened to resolve an individual access issue.
- Final verification should confirm that the required services work while security restrictions remain enforced.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platforms Studied:** Microsoft Entra ID / Microsoft 365  
**Professional Experience Claimed:** None – Practical Training Exercise
