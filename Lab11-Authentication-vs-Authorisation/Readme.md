# Lab 11 – Microsoft Entra: Authentication vs Authorisation

**Environment:** Simulated Microsoft Entra ID / Microsoft 365  
**Role:** IT Support Technician  
**Ticket:** INC-011  
**Priority:** High  
**Status:** Resolved – Closed

## 1. Scenario

Emily Parker, an employee in the Finance Department, reported two problems accessing the company's Finance Dashboard application.

She could use Microsoft Outlook from her company laptop but could not access Finance Dashboard.

When attempting to access the same application from her personal phone, she received a Microsoft sign-in error.

Emily needed Finance Dashboard to prepare an urgent financial report.

**User Details:**
- Name: Emily Parker
- Username: emily.parker@contoso.com
- Department: Finance
- Affected application: Finance Dashboard

## 2. Objective

Investigate the different application access failures, distinguish between authentication and authorisation issues, and identify appropriate resolutions without weakening company security controls.

## 3. Initial Investigation

The user was contacted to verify her identity and clarify the reported problems.

The investigation included:

- Reviewing recent successful and unsuccessful sign-ins.
- Checking the user's account status and licence.
- Investigating access permissions for Finance Dashboard.
- Comparing the company laptop and personal phone.
- Reviewing application access requirements.

### Account Information

| Property | Result |
|---|---|
| Identity verification | Successful |
| Account status | Enabled |
| Microsoft 365 licence | Active |
| Department | Finance |
| Last successful Microsoft 365 sign-in | 08:35 |
| Company laptop | Microsoft Entra joined and compliant |
| Personal phone | Registered; compliance initially unknown |

## 4. Sign-in Investigation

The following activity was identified in the simulated sign-in records.

| Time | Device | Application | Result |
|---|---|---|---|
| 08:35 | Company laptop | Outlook | Successful |
| 09:10 | Company laptop | Finance Dashboard | Access denied |
| 09:18 | Personal phone | Finance Dashboard | Sign-in failed |

The investigation confirmed that successful Microsoft 365 authentication did not automatically provide access to Finance Dashboard.

The two application access failures were investigated separately.

## 5. Application Access Investigation

The user's application permissions and licence assignments were reviewed.

| Check | Result |
|---|---|
| Microsoft 365 licence | Active |
| Finance Dashboard licence | Assigned |
| Application assignment required | Yes |
| SG-Finance-Users | Member |
| SG-Finance-Dashboard | Not a member |
| Manager approval for Dashboard | Confirmed |

The Finance Manager confirmed that Emily required access to the application.

### Laptop Authentication Details

| Field | Result |
|---|---|
| Password authentication | Successful |
| MFA | Successful |
| Application assignment | Missing |
| Overall result | Access denied |

**Finding:**

Emily had successfully authenticated but lacked the security group membership required to access Finance Dashboard.

This was an authorisation problem rather than an authentication failure.

## 6. Personal Phone Investigation

The failed sign-in from Emily's personal phone was investigated.

| Field | Result |
|---|---|
| Password authentication | Successful |
| MFA | Successful |
| Conditional Access | Failure |
| Device compliance | Not compliant |
| Overall result | Sign-in blocked |

The password and MFA verification were successful.

However, access was blocked because the personal phone did not meet the company's device compliance requirements.

### Security Review

The Finance Manager confirmed a possible business need for personal phone access.

The IT Security team assessed the device and confirmed that it did not satisfy the existing compliance policy.

The device was not authorised to access Finance Dashboard under its current configuration.

## 7. Corrective Actions

### Company Laptop

The following action was approved and performed in the simulation:

- Added Emily to `SG-Finance-Dashboard`.

The security group membership was verified.

Emily then tested Finance Dashboard from her company laptop.

**Result:** Application access restored successfully.

### Personal Phone

The Conditional Access restriction was retained.

No exception was granted because the personal phone did not satisfy the organisation's device security requirements.

Emily and her manager were informed that the device could not currently be used to access Finance Dashboard.

The compliant company laptop remained the approved method of access.

## 8. Final Verification

| Verification | Result |
|---|---|
| SG-Finance-Dashboard membership | Assigned |
| Finance Dashboard – Company laptop | Successful |
| Finance Dashboard – Personal phone | Blocked as designed |
| Conditional Access policy | Unchanged |
| User and manager notification | Completed |

The technical access issue affecting the company laptop was resolved.

The restriction affecting the personal phone remained in place in accordance with company security policy.

## 9. Evidence

The following evidence was provided during the simulated investigation.

| Evidence | Description |
|---|---|
| E01 | User account enabled with an active Microsoft 365 licence |
| E02 | Company laptop compliant with Entra requirements |
| E03 | Outlook authentication successful |
| E04 | Finance Dashboard access denied from company laptop |
| E05 | Missing SG-Finance-Dashboard group membership |
| E06 | Manager approval for Finance Dashboard access |
| E07 | Personal phone sign-in blocked by Conditional Access |
| E08 | IT Security confirmation of device non-compliance |
| E09 | Successful Finance Dashboard access after group assignment |
| E10 | Personal phone restriction retained and communicated |

**Evidence limitation:** All evidence was generated within a simulated Microsoft Entra training environment. No live tenant, user account, group membership or Conditional Access policy was modified.

## 10. Findings & Resolution

### Root Cause – Company Laptop

Emily was not a member of the security group required for Finance Dashboard access.

Although authentication succeeded, the application denied access because the required authorisation was missing.

### Root Cause – Personal Phone

The personal phone failed the device compliance requirements enforced through Microsoft Entra Conditional Access.

The restriction was functioning as intended.

### Resolution

The approved Finance Dashboard group membership was assigned.

Emily successfully accessed the application from her company laptop.

The Conditional Access restriction on the non-compliant personal phone remained unchanged.

The user and Finance Manager were informed of the outcome.

**Final Ticket Status: Resolved – Closed**

## 11. Skills Practised

- Microsoft Entra user account investigation
- Authentication versus authorisation
- Microsoft 365 licence verification
- Application assignment troubleshooting
- Security group membership analysis
- Sign-in log investigation
- Conditional Access troubleshooting
- Device compliance evaluation
- Least privilege access management
- IT Security coordination
- IT Support incident documentation

## 12. Lessons Learned

- Authentication and authorisation are separate processes.
- Successful password and MFA verification do not guarantee application access.
- Application access may require specific security group memberships.
- Different devices can experience different access failures for the same application.
- Conditional Access can block a user even after successful authentication.
- Business approval does not automatically override organisational security requirements.
- Security policies should not be weakened to resolve an individual access request.
- Troubleshooting should distinguish between technical faults and intentional access restrictions.
- Final verification should confirm both restored functionality and continued enforcement of required security controls.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platforms Studied:** Microsoft Entra ID / Microsoft 365  
**Professional Experience Claimed:** None – Practical Training Exercise
