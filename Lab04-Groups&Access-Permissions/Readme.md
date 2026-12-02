# Lab 04 – Microsoft Entra: Groups & Access Permissions

**Environment:** Simulated Microsoft Entra ID and ERP Application  
**Role:** IT Support Technician  
**Ticket:** SR-004  
**Priority:** Medium  
**Status:** Resolved – Closed

## 1. Scenario

Emma Wilson, a new Purchasing Assistant, joined the Purchasing Department and required access to departmental shared files and the company's purchasing ERP application.

Her manager, David Miller, submitted a request to configure the necessary access permissions.

**User Details:**
- **Name:** Emma Wilson
- **Username:** emma.wilson@contoso.com
- **Department:** Purchasing
- **Job Title:** Purchasing Assistant
- **Manager:** David Miller

The objective was to provide the required access without granting unnecessary privileges.

## 2. Objective

Investigate and configure appropriate Microsoft Entra security group memberships and ERP application permissions for a new employee, following the principle of least privilege.

## 3. Requirements

1. Verify the employee's account status and access request.
2. Investigate existing Microsoft Entra security groups.
3. Identify the appropriate groups and permissions for the employee's responsibilities.
4. Avoid granting unnecessary or excessive permissions.
5. Apply the approved group membership changes.
6. Verify access to purchasing files and the ERP application.
7. Investigate and resolve any missing application permissions.
8. Document the investigation, changes and final results.

## 4. Investigation & Actions Taken

### Step 1 – Initial Account Investigation

The employee's account was located in Microsoft Entra ID.

**Findings:**
- Account status: Enabled
- Department: Purchasing
- Job title: Purchasing Assistant
- Existing security group memberships: None

An employee with similar responsibilities in the Purchasing Department was identified to help determine the appropriate access requirements.

### Step 2 – Security Group Investigation

The available Microsoft Entra security groups were reviewed.

| Security Group | Access Provided |
|---|---|
| SG-Purchasing-Read | Read-only access to purchasing shared files |
| SG-Purchasing-Edit | Read and edit access to purchasing shared files |
| SG-Purchasing-ERP | Access to the purchasing ERP application |
| SG-Purchasing-Managers | Purchasing management resources |
| SG-Finance-Read | Read-only access to Finance files |

Two existing employees were used for comparison:

**Anna – Purchasing Assistant**
- SG-Purchasing-Read
- SG-Purchasing-ERP

**David – Purchasing Manager**
- SG-Purchasing-Edit
- SG-Purchasing-ERP
- SG-Purchasing-Managers

Anna's responsibilities were similar to Emma's, making her group memberships a useful reference.

### Step 3 – Manager Approval and Access Requirements

The manager confirmed Emma's responsibilities and access requirements.

| Permission | Required |
|---|---|
| View purchasing shared files | Yes |
| Edit purchasing shared files | No |
| Access purchasing ERP | Yes |
| View Purchase Orders | Yes |
| Create Purchase Orders | Yes |
| Approve Purchase Orders | No |
| Access management files | No |

Based on these requirements, the following Microsoft Entra groups were selected:

- **SG-Purchasing-Read**
- **SG-Purchasing-ERP**

Additional group memberships were not required.

### Step 4 – Security Group Assignment

In the simulated Microsoft Entra environment, Emma was added to the two approved security groups.

**Group Membership Results:**

| Security Group | Status |
|---|---|
| SG-Purchasing-Read | Assigned |
| SG-Purchasing-ERP | Assigned |
| SG-Purchasing-Edit | Not assigned |
| SG-Purchasing-Managers | Not assigned |
| SG-Finance-Read | Not assigned |

The group membership changes were confirmed successfully.

### Step 5 – Initial Access Verification

Emma tested access to the required company resources.

| Access Test | Result |
|---|---|
| Open purchasing shared files | Successful |
| Edit purchasing shared files | Access denied |
| Sign in to purchasing ERP | Successful |
| View Purchase Orders | Successful |
| Create Purchase Orders | Access denied |
| Approve Purchase Orders | Access denied |

**Finding:**

Although Emma could access the ERP application, she could not create Purchase Orders.

This indicated that ERP access and internal application permissions were controlled separately.

### Step 6 – ERP Permission Investigation

The issue was referred to the ERP Application Support team.

The team reviewed Emma's internal ERP permissions.

| ERP Permission | Current Status | Approved Requirement |
|---|---|---|
| View Purchase Orders | Enabled | Enabled |
| Create Purchase Orders | Disabled | Enabled |
| Edit Purchase Orders | Disabled | Disabled |
| Approve Purchase Orders | Disabled | Disabled |
| Delete Purchase Orders | Disabled | Disabled |

**Root Cause:**

Emma had been granted access to the ERP application through the appropriate Microsoft Entra security group, but the internal ERP permission to create Purchase Orders had not been enabled.

### Step 7 – ERP Permission Update

The ERP Application Support team applied the approved permission change.

**Permission enabled:**
- Create Purchase Orders

**Permissions unchanged:**
- View Purchase Orders – Enabled
- Edit Purchase Orders – Disabled
- Approve Purchase Orders – Disabled
- Delete Purchase Orders – Disabled

No additional Microsoft Entra group memberships were required.

### Step 8 – Final Access Verification

After the ERP permission update, Emma tested the required resources again.

| Verification Test | Result |
|---|---|
| View purchasing files | Successful |
| Edit purchasing files | Denied as expected |
| Access ERP application | Successful |
| View Purchase Orders | Successful |
| Create Purchase Orders | Successful |
| Approve Purchase Orders | Denied as expected |

Emma confirmed that she could perform her approved Purchasing Assistant responsibilities.

## 5. Evidence

The following evidence was provided during the simulated investigation.

| Evidence | Description |
|---|---|
| E01 | User account enabled with no initial security group memberships |
| E02 | Existing Purchasing security groups and their access permissions |
| E03 | Group memberships of employees with comparable responsibilities |
| E04 | Manager-approved access requirements |
| E05 | Successful assignment of the two Microsoft Entra security groups |
| E06 | Initial access test showing the missing ERP Create Purchase Orders permission |
| E07 | ERP permission configuration after the Application Support update |
| E08 | Successful final access verification |

**Note:** All evidence was generated within a simulated training environment. No live Microsoft Entra security groups or ERP permissions were modified.

## 6. Findings & Resolution

### Root Cause

The initial ERP access issue was caused by a missing application-level permission.

Although Emma had the appropriate Microsoft Entra group membership to access the purchasing ERP application, she did not have permission to create Purchase Orders.

### Resolution

Emma was assigned to the following Microsoft Entra security groups:

- SG-Purchasing-Read
- SG-Purchasing-ERP

The ERP Application Support team enabled the Create Purchase Orders permission.

All other application permissions remained unchanged.

### Security Considerations

The principle of least privilege was followed throughout the investigation.

Emma received only the access required for her role. Management permissions, purchasing file editing rights and Purchase Order approval permissions were not granted.

### Final Result

The user successfully accessed the required departmental files and ERP application.

She was able to create Purchase Orders without receiving additional administrative or approval privileges.

**Final Ticket Status: Resolved – Closed**

## 7. Skills Practised

- Microsoft Entra ID user account investigation
- Security group membership management
- Group-based access control
- Role-based access requirements analysis
- Principle of least privilege
- Microsoft Entra and ERP permission differentiation
- ERP application access troubleshooting
- Coordination between IT Support and Application Support
- User access verification
- Service request documentation

## 8. Lessons Learned

- Microsoft Entra security groups can control access to company resources and applications.
- Access to an application does not automatically grant permission to perform every operation within that application.
- Employees with similar responsibilities can provide useful references when investigating access requirements, but permissions must still be approved.
- ERP application permissions may require separate administration from Microsoft Entra group memberships.
- The principle of least privilege helps prevent unnecessary or excessive access.
- Access requests should be verified through functional testing before a service ticket is closed.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platforms Studied:** Microsoft Entra ID / ERP Application  
**Professional Experience Claimed:** None – Practical Training Exercise
