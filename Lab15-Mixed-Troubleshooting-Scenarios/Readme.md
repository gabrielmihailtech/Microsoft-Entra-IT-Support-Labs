# Lab 15 – Microsoft Entra: Mixed Troubleshooting Scenarios

**Repository:** Microsoft-Entra-IT-Support-Labs  
**Environment:** Simulated Microsoft Entra ID / Microsoft 365 / SharePoint  
**Role:** IT Support Technician  
**Ticket:** INC-015  
**Priority:** Medium  
**Status:** Resolved – Closed

## 1. Scenario

Daniel Murphy, an employee in the Project Management Department, reported that he could no longer access the Project-Reports SharePoint site or the Project Dashboard application.

Both applications had worked the previous day.

Microsoft Teams continued to work normally, and Daniel confirmed that he had not changed his password or laptop.

The issue prevented him from completing his project reports.

## 2. Objective

Investigate the access failures, identify the root cause, confirm that access restoration is authorised, and verify that the affected applications work before closing the incident.

## 3. Initial Investigation

The user’s identity and account status were verified.

| Check | Result |
|---|---|
| Identity verification | Successful |
| Account | Enabled |
| Microsoft 365 licence | Active |
| Teams access | Working |
| SharePoint access | Denied |
| Project Dashboard access | Denied |
| Company laptop | Same device as previous day |

The investigation focused on the affected applications rather than repeating checks for Teams, which was already functioning.

## 4. Sign-in Log Investigation

Microsoft Entra sign-in records were reviewed.

| Time | Application | Authentication | Result |
|---|---|---|---|
| 08:35 | Teams | Password and MFA successful | Success |
| 08:42 | SharePoint | Password and MFA successful | Access denied |
| 08:50 | Project Dashboard | Password and MFA successful | Access denied |

Authentication had succeeded for the affected applications, suggesting that the issue was related to authorisation rather than incorrect credentials.

## 5. Application Access Investigation

### SharePoint

- Site: `Project-Reports`
- Required access group: `SG-Project-Reports-Members`
- Daniel's membership: Missing
- Previous access: Confirmed on 16 December 2026

### Project Dashboard

- Enterprise application assignment required: Yes
- Required group: `SG-Project-Dashboard-Users`
- Daniel's membership: Missing
- Previous access: Confirmed on 16 December 2026

Both applications required access that Daniel no longer had.

## 6. Authorisation Verification

Daniel's manager confirmed that he still required access to both applications for his project reporting responsibilities.

No Security restriction or approved access-removal request was identified.

The investigation continued to establish why the group memberships had changed.

## 7. Microsoft Entra Audit Log Investigation

The audit records showed the following activity:

| Date / Time | Activity | Initiated By |
|---|---|---|
| 16 Dec, 17:20 | Removed Daniel from `SG-Project-Dashboard-Users` | IT Admin – Sarah |
| 16 Dec, 17:22 | Removed Daniel from `SG-Project-Reports-Members` | IT Admin – Sarah |
| 16 Dec, 17:25 | Updated group memberships | IT Admin – Sarah |

Sarah was contacted to verify whether these changes were intentional.

She confirmed that both removals had occurred accidentally during a scheduled access review.

There was no approved request to remove Daniel's access.

## 8. Root Cause

**Accidental removal of two group memberships during an administrative access review.**

This resulted in:

- Loss of access to the SharePoint Project-Reports site.
- Loss of assignment to the Project Dashboard application.

The issue was not caused by an incorrect password, failed MFA, an inactive account or a Microsoft 365 licence problem.

## 9. Resolution

Following manager confirmation and verification with Sarah, restoration of the previous access was authorised.

The simulated resolution actions were:

1. Added Daniel back to `SG-Project-Reports-Members`.
2. Added Daniel back to `SG-Project-Dashboard-Users`.
3. Confirmed the updated group memberships.
4. Requested that Daniel test both applications.
5. Recorded his confirmation in the incident.

No additional privileges were granted beyond the previously authorised access.

## 10. Final Verification

| Verification | Result |
|---|---|
| SharePoint group membership | Restored |
| Dashboard group membership | Restored |
| SharePoint access | Successful |
| Project Dashboard access | Successful |
| Microsoft Teams | Still working |
| User confirmation | Received |
| Ticket | Resolved and Closed |

Daniel confirmed that both applications were working again.

## 11. Skills Practised

- Microsoft Entra user account verification
- Sign-in log analysis
- Authentication versus authorisation troubleshooting
- SharePoint access investigation
- Enterprise application group assignment investigation
- Microsoft Entra audit log analysis
- Group membership troubleshooting
- Access review investigation
- Manager authorisation verification
- IT Administrator coordination
- User acceptance testing
- IT incident closure

## 12. Lessons Learned

- Successful password and MFA authentication does not guarantee application authorisation.
- When one Microsoft 365 application works but others fail, investigate the affected services specifically.
- Recent administrative changes can explain sudden access failures.
- Audit logs help identify who made a change and when.
- Previously authorised access should not be restored without checking why it was removed.
- The administrator responsible for a change should be consulted when its purpose is unclear.
- Restoring the correct group memberships can resolve application access issues.
- User confirmation is important before closing an incident.
- Avoid repeating checks that have already been completed unless new evidence justifies them.

## 13. Simulation Disclaimer

This laboratory was completed as a simulated IT Support investigation.

All user details, log entries, group changes, approvals and verification results were fictional training data.

No production Microsoft Entra ID, SharePoint or Microsoft 365 environment was modified.

**Lab 15 Status:** Completed  
**Ticket INC-015:** Resolved – Closed
