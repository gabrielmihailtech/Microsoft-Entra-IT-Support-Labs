# Lab 08 – Microsoft Entra: Administrative Roles & Least Privilege

**Environment:** Simulated Microsoft Entra ID  
**Role:** IT Administrator  
**Ticket:** SR-008  
**Priority:** Medium  
**Status:** Completed

## 1. Scenario

James Carter, a new Junior IT Support Technician, requires administrative access to perform specific IT Support activities.

His manager has requested permissions to assist employees with account issues, reset passwords and troubleshoot authentication problems.

**User Details:**
- **Name:** James Carter
- **Username:** james.carter@contoso.com
- **Department:** IT Support
- **Job Title:** Junior IT Support Technician
- **Requested by:** IT Support Manager

The objective is to provide sufficient administrative access without granting unnecessary privileges.

## 2. Objective

Investigate the administrative access requirements for a Junior IT Support Technician and assign appropriate Microsoft Entra administrative roles following the principle of least privilege.

## 3. Requirements

1. Verify the user's account and administrative access request.
2. Identify the administrative tasks required for the position.
3. Investigate available Microsoft Entra administrative roles.
4. Select appropriate roles without granting excessive permissions.
5. Confirm the required approval and security controls.
6. Verify that assigned roles allow the necessary operations.
7. Determine how administrative privileges should be handled following a department transfer.
8. Document the investigation, decisions and verification results.

## 4. Investigation & Actions Taken

### Step 1 – Initial Access Investigation

The administrative access request was reviewed.

The investigation focused on:

- Confirming the employee's responsibilities with the IT Support Manager.
- Reviewing the user's existing group memberships and administrative privileges.
- Verifying the user's account status.
- Identifying the specific administrative operations required.

The initial request did not specify which Microsoft Entra administrative roles should be assigned.

### Step 2 – Manager Confirmation

The IT Support Manager confirmed the following responsibilities:

| Administrative Task | Required |
|---|---|
| View user accounts | Yes |
| Reset passwords for standard users | Yes |
| Review sign-in logs | Yes |
| Manage MFA methods | No |
| Create or delete user accounts | No |
| Assign administrative roles | No |
| Modify Conditional Access policies | No |

The request was evaluated against the principle of least privilege.

### Step 3 – Administrative Role Investigation

The available Microsoft Entra administrative roles were reviewed.

| Administrative Role | General Purpose |
|---|---|
| Global Administrator | Broad administrative control across Microsoft Entra |
| User Administrator | Management of many user account properties and operations |
| Password Administrator | Password reset operations for supported users |
| Reports Reader | Read access to reporting information and sign-in logs |
| Authentication Administrator | Management of authentication methods for supported users |

The investigation determined that James did not require broad user management, MFA administration or Global Administrator privileges.

### Step 4 – Role Selection

The following roles were selected:

**Password Administrator**
- Allows password resets for supported user accounts.
- Supports the approved account recovery responsibilities.

**Reports Reader**
- Provides access to relevant reporting information.
- Supports authentication troubleshooting through sign-in log analysis.

The Authentication Administrator role was considered but excluded because managing MFA methods was not part of James's approved responsibilities.

The Global Administrator role was also excluded because its privileges exceeded the requirements of the position.

### Step 5 – Administrative Role Assignment

In the simulated Microsoft Entra environment, the approved roles were assigned.

| Role | Assignment Status |
|---|---|
| Password Administrator | Assigned |
| Reports Reader | Assigned |
| Authentication Administrator | Not assigned |
| Global Administrator | Not assigned |

No additional administrative privileges were granted.

### Step 6 – MFA Support Request

After receiving the approved administrative roles, James received a support request from an employee in the Finance Department.

The employee had lost access to Microsoft Authenticator and required assistance with MFA recovery.

**Investigation:**

James's assigned roles did not provide the required permissions to manage the user's registered authentication methods.

**Action:**

The request was referred to an appropriately authorised administrator or support team.

James did not receive additional permanent administrative privileges to resolve this individual ticket.

### Step 7 – Administrative Permission Verification

The following operations were tested in the simulated environment:

| Operation | Result |
|---|---|
| Reset a standard user's password | Allowed |
| Review sign-in logs | Allowed |
| Manage MFA methods | Denied |
| Modify Conditional Access policies | Denied |
| Assign administrative roles | Denied |

The results confirmed that James had the permissions required for his approved responsibilities without unnecessary administrative access.

### Step 8 – Department Transfer Scenario

An additional scenario was introduced in which James would transfer from IT Support to the Purchasing Department the following week.

The required actions were identified:

1. Revoke the Password Administrator role when James's IT Support responsibilities end.
2. Revoke the Reports Reader role when those responsibilities end.
3. Review the access requirements for the new Purchasing position.
4. Assign approved Purchasing access from the effective transfer date.
5. Verify that James no longer has unnecessary IT administrative privileges.

The changes should be coordinated with the effective transfer date to avoid retaining unnecessary access.

## 5. Evidence

The following evidence was provided during the simulated investigation.

| Evidence | Description |
|---|---|
| E01 | Administrative access request for James Carter |
| E02 | Manager-confirmed list of required and prohibited administrative activities |
| E03 | Available Microsoft Entra administrative roles |
| E04 | Password Administrator and Reports Reader role selection |
| E05 | Simulated confirmation of assigned administrative roles |
| E06 | MFA support request requiring escalation |
| E07 | Verification of allowed and denied administrative operations |
| E08 | Department transfer and administrative privilege removal requirements |

**Evidence limitation:** All evidence was generated within a simulated Microsoft Entra training environment. No live administrative roles were assigned or revoked.

## 6. Findings & Resolution

### Findings

James required permission to reset passwords for supported users and review Microsoft Entra sign-in logs.

He did not require permissions to manage MFA methods, modify Conditional Access policies, create or delete users, or assign administrative roles.

Assigning Global Administrator or broader administrative roles would have provided excessive privileges.

### Resolution

The following Microsoft Entra administrative roles were assigned in the simulation:

- Password Administrator
- Reports Reader

Administrative operations were tested to confirm that the required functions were available and unauthorised functions remained restricted.

An MFA administration request was escalated to the appropriate authorised support team.

### Security Considerations

The principle of least privilege was followed by granting only the required administrative roles.

Unnecessary administrative permissions were excluded.

The investigation also established that administrative privileges should be reviewed and removed when employees change responsibilities or departments.

### Final Result

James received the administrative privileges required for his approved IT Support responsibilities.

All required operations were available, while unrelated administrative capabilities remained restricted.

**Final Ticket Status: Completed**

## 7. Skills Practised

- Microsoft Entra administrative role investigation
- Role-Based Access Control (RBAC)
- Password Administrator role selection
- Reports Reader role selection
- Least privilege access management
- Administrative permission verification
- Understanding the separation of administrative responsibilities
- Escalation of requests requiring higher privileges
- Administrative access review during department transfers
- IT Support service request documentation

## 8. Lessons Learned

- Administrative roles should be assigned according to specific responsibilities rather than job titles alone.
- Global Administrator should not be used when more limited roles can satisfy the business requirements.
- Password administration and MFA method administration are separate responsibilities.
- Multiple limited administrative roles may be appropriate when a single role does not meet the approved requirements.
- Support technicians should escalate tasks that exceed their assigned permissions.
- Administrative privileges should be removed when they are no longer required.
- Access verification should confirm both permitted and restricted operations.
- The principle of least privilege reduces unnecessary exposure of administrative capabilities.

---

**Lab Type:** Scenario-Based IT Administration Simulation  
**Platform Studied:** Microsoft Entra ID  
**Professional Experience Claimed:** None – Practical Training Exercise
