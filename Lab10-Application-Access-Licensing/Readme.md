# Lab 10 – Microsoft Entra: Application Access & Licensing

**Environment:** Simulated Microsoft Entra ID / Microsoft 365  
**Role:** IT Support Technician  
**Ticket:** INC-010  
**Priority:** Medium  
**Status:** Resolved – Closed

## 1. Scenario

Alex Morgan, an employee in the Operations Department, reported that he could access Microsoft 365, Outlook and Teams but was unable to open the company's Project Management application.

The application displayed an access denied message.

Other employees in the Operations Department could access the application successfully.

**User Details:**
- **Name:** Alex Morgan
- **Username:** alex.morgan@contoso.com
- **Department:** Operations
- **Affected application:** Project Management

## 2. Objective

Investigate why a user can authenticate successfully to Microsoft 365 but cannot access a specific business application.

Identify the underlying cause and restore access while maintaining appropriate security controls.

## 3. Requirements

1. Verify the user's account status and licence assignment.
2. Investigate application access requirements.
3. Review security group memberships and application permissions.
4. Identify whether the problem is related to authentication, authorisation or licensing.
5. Investigate recent administrative changes.
6. Recommend and implement approved corrective actions.
7. Verify that access is restored without granting unnecessary privileges.
8. Document the investigation, findings and resolution.

## 4. Investigation & Actions Taken

### Step 1 – Initial Investigation

The user was contacted to determine when the application last worked correctly.

The investigation included:

- Reviewing the last successful application sign-in.
- Verifying the user's account status and licence.
- Checking recent authentication activity.
- Identifying any changes that could have affected application access.

**Findings:**

| Property | Result |
|---|---|
| Account status | Enabled |
| Microsoft 365 licence | Business Standard |
| Last successful Microsoft 365 sign-in | 11 December 2026, 08:45 |
| Last successful Project Management sign-in | 8 December 2026, 16:20 |
| Project Management access | Denied since 9 December |
| Recent password changes | None |

The user confirmed that the application had worked previously and that no password or device changes had been made.

### Step 2 – Device and Sign-in Verification

The user was asked to test the application from another company device.

| Device / Service | Result |
|---|---|
| Original company laptop | Access denied |
| Another company laptop | Access denied |
| Outlook | Working |
| Microsoft Teams | Working |

The problem occurred on both company laptops, suggesting that it was not limited to one device.

### Step 3 – Application Sign-in Log Investigation

The simulated application sign-in history was reviewed.

| Date / Time | IP Address | Result |
|---|---|---|
| 8 Dec, 16:20 | 192.0.2.25 | Successful |
| 9 Dec, 09:10 | 192.0.2.25 | Access denied |
| 10 Dec, 09:05 | 192.0.2.25 | Access denied |
| 11 Dec, 09:00 | 192.0.2.25 | Access denied |

All recorded attempts originated from the same simulated IP address.

No additional sign-in attempts or unusual locations were identified.

**Finding:** The available evidence did not indicate a device-specific or location-related problem.

### Step 4 – Manager Confirmation

The Operations Manager was contacted to verify whether Alex still required access.

The manager confirmed that:

- Alex required the Project Management application for his daily work.
- No changes to his access had been requested.

This confirmed that the business requirement for access remained valid.

### Step 5 – Group Membership and Audit Log Investigation

Microsoft Entra group memberships and administrative audit records were reviewed.

| Check | Result |
|---|---|
| Account enabled | Yes |
| Microsoft 365 Business Standard | Assigned |
| SG-Operations | Member |
| SG-ProjectManagement-Users | Not a member |
| Application assignment required | Yes |
| Audit log – 8 Dec, 17:05 | User removed from SG-ProjectManagement-Users |
| Change performed by | IT Administrator |
| Approval reference | Not found |

**Finding:**

Alex had been removed from the security group required for access to the Project Management application.

The removal occurred after his last successful application sign-in.

### Step 6 – Administrative Change Verification

The IT Administrator responsible for the change was contacted.

The administrator confirmed that Alex had been accidentally removed while inactive application accounts were being reviewed.

There was no intended security restriction.

The Operations Manager and IT team approved restoring the user's application access.

### Step 7 – Access Restoration

In the simulated Microsoft Entra environment, Alex was added back to:

`SG-ProjectManagement-Users`

No additional administrative privileges or unrelated security group memberships were assigned.

### Step 8 – Final Verification

Alex was asked to sign in again and confirm that the application worked.

| Verification | Result |
|---|---|
| SG-ProjectManagement-Users membership | Restored |
| Project Management sign-in | Successful |
| Application functionality | Working |
| Manager approval | Confirmed |
| User confirmation | Received |

The user successfully accessed the Project Management application.

The ticket was documented and closed.

## 5. Evidence

The following evidence was provided during the simulated investigation.

| Evidence | Description |
|---|---|
| E01 | User account enabled with Microsoft 365 Business Standard |
| E02 | Successful Microsoft 365 authentication |
| E03 | Failed Project Management application access on two devices |
| E04 | Application sign-in history from 8–11 December |
| E05 | Manager confirmation of continued business access requirements |
| E06 | Missing SG-ProjectManagement-Users group membership |
| E07 | Administrative audit record showing group membership removal |
| E08 | IT Administrator confirmation of accidental removal |
| E09 | Restored group membership and successful application verification |

**Evidence limitation:** All evidence was generated within a simulated Microsoft Entra training environment. The IP address belongs to a documentation range. No live tenant, user account, group membership or production application was modified.

## 6. Findings & Resolution

### Root Cause

Alex was accidentally removed from the Microsoft Entra security group `SG-ProjectManagement-Users` during an administrative review.

Because the Project Management application required group-based assignment, the removal resulted in access being denied.

The problem was related to authorisation rather than Microsoft 365 authentication or licensing.

### Resolution

After confirming the business requirement and reviewing the administrative change, the IT team approved restoring Alex's group membership.

Alex was added back to the required security group.

The user successfully signed in to the Project Management application and confirmed that access was restored.

### Security Considerations

- No unnecessary administrative privileges were granted.
- The previous access removal was investigated before being reversed.
- Business approval was confirmed.
- The restored group membership matched the user's responsibilities.
- The access change was documented for audit purposes.

### Preventive Recommendations

- Ensure application access changes are associated with approved requests.
- Record reasons for adding or removing group memberships.
- Review affected users before bulk access changes.
- Maintain appropriate audit records for administrative modifications.
- Introduce additional verification for changes affecting active application users.

### Final Result

The required application access was successfully restored.

Alex confirmed that the Project Management application was functioning correctly.

**Final Ticket Status: Resolved – Closed**

## 7. Skills Practised

- Microsoft Entra user account investigation
- Microsoft 365 licence verification
- Application access troubleshooting
- Authentication versus authorisation
- Security group membership analysis
- Application assignment investigation
- Administrative audit log review
- Access change approval
- Least privilege access management
- User access restoration
- IT Support incident documentation

## 8. Lessons Learned

- Successful Microsoft 365 authentication does not guarantee access to every business application.
- Application access can depend on Microsoft Entra security group membership.
- A valid Microsoft 365 licence does not automatically provide access to third-party or internal business applications.
- Administrative changes can unintentionally interrupt access to critical resources.
- Audit logs can help identify when and by whom access permissions were changed.
- Removed permissions should not be restored without checking the reason for the original change.
- Business requirements and appropriate approvals should be verified before restoring application access.
- Final verification should confirm that the affected application is functioning, not merely that the user can sign in.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platforms Studied:** Microsoft Entra ID / Microsoft 365  
**Professional Experience Claimed:** None – Practical Training Exercise
