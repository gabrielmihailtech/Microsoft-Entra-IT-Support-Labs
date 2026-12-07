# Lab 07 – Microsoft Entra: Identity & Access Investigation

**Environment:** Simulated Microsoft Entra ID / Microsoft 365  
**Role:** IT Support Technician  
**Ticket:** INC-007  
**Priority:** Medium  
**Status:** Resolved – Closed

## 1. Scenario

Robert Evans, a Finance Analyst who had recently transferred from the Purchasing Department to Finance, reported that he could access Microsoft 365 and his email but could not open the Finance Reporting application.

He also noticed that he could still access resources belonging to his previous department.

**User Details:**
- **Name:** Robert Evans
- **Username:** robert.evans@contoso.com
- **Current Department:** Finance
- **Previous Department:** Purchasing
- **Job Title:** Finance Analyst

The Service Desk received a ticket requesting an investigation and correction of the user's access permissions.

## 2. Objective

Investigate and resolve access issues following an employee's department transfer, ensuring that the user receives the required permissions for the new role and that unnecessary access from the previous department is removed.

## 3. Requirements

1. Verify the user's account status and department information.
2. Investigate existing Microsoft Entra security group memberships.
3. Identify the reason for the Finance Reporting application access failure.
4. Determine whether the user retains unnecessary access to Purchasing resources.
5. Obtain approval for the required access changes.
6. Apply appropriate group membership changes following the principle of least privilege.
7. Verify access to the required Finance resources and removal of unnecessary Purchasing permissions.
8. Document the investigation, changes and final results.

## 4. Investigation & Actions Taken

### Step 1 – Initial Account Investigation

The user account was reviewed in the simulated Microsoft Entra environment.

**Findings:**

| Property | Result |
|---|---|
| Account status | Enabled |
| Department | Finance |
| Previous department | Purchasing |
| Job title | Finance Analyst |
| Microsoft 365 licence | Assigned |
| Last successful sign-in | 7 December 2026, 09:10 |

The account was active and authentication was functioning correctly.

The issue was therefore investigated as an access permission problem rather than an authentication failure.

### Step 2 – Security Group Membership Investigation

Robert's existing Microsoft Entra security group memberships were reviewed.

| Security Group | Initial Membership |
|---|---|
| SG-Purchasing-Read | Member |
| SG-Purchasing-ERP | Member |
| SG-Finance-Read | Not a member |
| SG-Finance-Reporting | Not a member |
| SG-Finance-Managers | Not a member |

**Findings:**

- Robert retained access groups associated with his previous Purchasing role.
- He was not a member of the groups required for Finance resources.
- His existing memberships did not reflect his current department and responsibilities.

### Step 3 – Manager Approval and Access Requirements

The Finance Manager was contacted to confirm Robert's required access.

The Purchasing Manager was also consulted to verify whether any permissions from the previous department should be retained.

**Approved Access Requirements:**

| Resource | Manager Decision |
|---|---|
| Finance shared files – Read | Approved |
| Finance Reporting application | Approved |
| Finance Managers resources | Not approved |
| Purchasing shared files | Remove access |
| Purchasing ERP | Remove access |

The Finance Reporting application was confirmed to use the `SG-Finance-Reporting` security group for access assignment.

No additional access exceptions were identified.

### Step 4 – Access Modification Plan

Based on the approved requirements, the following changes were selected.

**Groups to add:**
- SG-Finance-Read
- SG-Finance-Reporting

**Groups to remove:**
- SG-Purchasing-Read
- SG-Purchasing-ERP

**Group not assigned:**
- SG-Finance-Managers

The proposed changes followed the principle of least privilege by assigning only the access required for Robert's new Finance Analyst role.

### Step 5 – Group Membership Changes

The approved membership changes were applied in the simulated Microsoft Entra environment.

| Security Group | Action | Result |
|---|---|---|
| SG-Finance-Read | Add | Successful |
| SG-Finance-Reporting | Add | Successful |
| SG-Purchasing-Read | Remove | Successful |
| SG-Purchasing-ERP | Remove | Successful |
| SG-Finance-Managers | No change | Not assigned |

The updated group memberships were confirmed.

### Step 6 – Finance Access Verification

Robert was asked to test the resources required for his new department.

**Results:**

| Access Test | Result |
|---|---|
| Finance Reporting application | Successful |
| Finance shared files | Successful |

Robert confirmed that he could access the Finance Reporting application and the required departmental documents.

### Step 7 – Previous Department Access Verification

The investigation also required confirmation that unnecessary Purchasing access had been removed.

| Access Test | Result |
|---|---|
| Purchasing ERP application | Denied as expected |
| Purchasing shared files | Denied as expected |

Both resources were checked because they were controlled by separate security groups.

The simulated verification confirmed that Robert no longer had access through the removed Purchasing group memberships.

## 5. Evidence

The following evidence was provided during the simulated investigation.

| Evidence | Description |
|---|---|
| E01 | User account enabled with Finance department information |
| E02 | Initial security group memberships showing retained Purchasing access |
| E03 | Missing Finance security group memberships |
| E04 | Manager-approved access requirements |
| E05 | Confirmation that Finance Reporting access was assigned through SG-Finance-Reporting |
| E06 | Successful addition of Finance groups and removal of Purchasing groups |
| E07 | Successful access to Finance Reporting and Finance shared files |
| E08 | Purchasing ERP and shared files denied as expected |

**Evidence limitation:** All evidence was generated within a simulated Microsoft Entra training environment. No live tenant, user account, group membership or production application permission was modified.

## 6. Findings & Resolution

### Root Cause

Robert's Microsoft Entra security group memberships had not been updated following his transfer from Purchasing to Finance.

He retained access groups associated with his previous department while lacking the group memberships required for Finance resources.

### Resolution

The following Finance security groups were assigned:

- SG-Finance-Read
- SG-Finance-Reporting

The following Purchasing security groups were removed:

- SG-Purchasing-Read
- SG-Purchasing-ERP

The Finance Managers group was not assigned because Robert's role did not require management-level access.

### Security Considerations

The access changes followed the principle of least privilege.

Unnecessary permissions associated with Robert's previous department were removed, reducing the risk of inappropriate access to Purchasing resources.

The investigation also demonstrated the importance of reviewing access permissions when employees transfer between departments.

### Final Result

Robert successfully accessed the Finance Reporting application and Finance shared files.

Access to Purchasing ERP and Purchasing shared files was denied as expected during the simulated tests.

**Final Ticket Status: Resolved – Closed**

## 7. Skills Practised

- Microsoft Entra ID user account investigation
- Security group membership analysis
- Group-based access management
- Employee department transfer administration
- Application access troubleshooting
- Authentication versus authorisation
- Least privilege access control
- Manager approval verification
- Removal of obsolete permissions
- Access verification and incident documentation

## 8. Lessons Learned

- Employee department transfers require updates to both newly required and previously assigned permissions.
- Successful authentication does not guarantee authorisation to access an application.
- Security group memberships must reflect current job responsibilities.
- Access requirements should be confirmed with authorised managers before making changes.
- Old department permissions should be removed unless there is a documented business requirement to retain them.
- Removing one application permission does not automatically remove access to other resources.
- Each affected resource should be tested separately after access changes.
- The principle of least privilege helps reduce unnecessary access to company systems.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platform Studied:** Microsoft Entra ID / Microsoft 365  
**Professional Experience Claimed:** None – Practical Training Exercise
