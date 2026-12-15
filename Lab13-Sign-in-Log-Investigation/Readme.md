# Lab 13 – Microsoft Entra: Sign-in Log Investigation

**Environment:** Simulated Microsoft Entra ID / Microsoft 365 / Microsoft Intune  
**Role:** IT Support Technician  
**Ticket:** INC-013  
**Priority:** High  
**Status:** IT Support Resolved – Security Follow-up Required

## 1. Scenario

Patrick O'Brien, an employee in the Operations Department, reported several Microsoft 365 access problems.

Outlook worked intermittently, while Teams and SharePoint displayed different authentication errors.

Patrick also received an unexpected Microsoft Authenticator notification that he had not initiated.

**User details:**
- Name: Patrick O'Brien
- Department: Operations
- Affected services: Microsoft Teams, SharePoint and Microsoft 365
- Business impact: Disruption to daily work

## 2. Objective

Investigate multiple authentication and access failures, identify possible security threats, and restore authorised access without weakening organisational security controls.

## 3. Initial Investigation

The user's identity and account configuration were verified.

| Check | Result |
|---|---|
| Identity verification | Successful |
| Account | Enabled |
| Microsoft 365 licence | Active, Teams included |
| Application access | Assigned |
| MFA | Enabled |
| Last successful sign-in before reported problems | 14 December, 13:15 |

Recent authentication activity and the originating IP addresses were examined.

## 4. Sign-in Log Analysis

| Date / Time | Application | IP Address | Result |
|---|---|---|---|
| 14 Dec, 13:15 | Outlook | 192.0.2.35 | Success |
| 14 Dec, 14:40 | Teams | 192.0.2.35 | Failure |
| 14 Dec, 15:05 | SharePoint | 198.51.100.70 | Failure |
| 14 Dec, 16:20 | Microsoft 365 | 203.0.113.90 | Failure |
| 15 Dec, 08:35 | Outlook | 192.0.2.35 | Success |
| 15 Dec, 09:10 | Teams | 192.0.2.35 | Failure |
| 15 Dec, 09:45 | Microsoft 365 | 203.0.113.90 | Failure |

The investigation identified three different IP addresses.

| IP Address | Simulated Location | Device |
|---|---|---|
| 192.0.2.35 | Ireland – Office | Company laptop |
| 198.51.100.70 | Ireland – Home | Personal laptop |
| 203.0.113.90 | Germany | Unknown device |

Patrick confirmed that he recognised the first two devices but did not recognise the attempts from Germany.

## 5. Suspicious Authentication Investigation

The unknown-device authentication events were investigated.

| Check | 14 Dec, 16:20 | 15 Dec, 09:45 |
|---|---|---|
| Password | Successful | Failed |
| MFA | Denied by user | Not reached |
| Overall sign-in | Failed | Failed |

Patrick confirmed that he had not initiated the unexpected MFA request and had denied it.

**Finding:** The correct password had been supplied during the suspicious authentication attempt on 14 December.

The password was therefore treated as potentially compromised.

No successful unauthorised session was identified in the available evidence.

### Account Protection Actions

The incident was escalated to the Security team.

The following actions were approved and performed in the simulation:

1. Temporarily blocked account sign-in.
2. Reset the user's password.
3. Revoked existing sign-in sessions.
4. Reviewed registered MFA methods.
5. Investigated successful authentication events for unauthorised access.

No unknown MFA methods or confirmed unauthorised sessions were identified.

The account remained temporarily blocked until the Security team approved restoring access.

## 6. Microsoft Teams Investigation

The failed Teams sign-in at 09:10 was examined.

| Check | Result |
|---|---|
| Teams service plan | Enabled |
| Password authentication | Successful |
| MFA | Successful |
| Error code | AADSTS53003 |
| Conditional Access | Failure |
| Applied policy | CA-Operations-Require-Compliant-Device |
| Device registration | Registered |
| Initial device compliance | Unknown |
| Overall sign-in | Blocked |

The investigation confirmed that the company laptop was registered with Microsoft Entra, but its compliance status required further investigation.

### Intune Device Investigation

The IT Security and Intune administration teams reviewed the device.

| Property | Result |
|---|---|
| Entra registration | Registered |
| Intune enrolment | Yes |
| Last successful Intune check-in | 10 December |
| Compliance status | Not compliant |
| Compliance issue | BitLocker protection disabled |
| Conditional Access requirement | Compliant device |

**Finding:** The company laptop did not meet the device compliance requirements enforced by Conditional Access.

### Resolution

The responsible IT team remediated the BitLocker configuration and confirmed that the device subsequently reported a compliant status in Intune.

The Conditional Access compliance requirement was then satisfied.

Teams access was successfully restored.

No Conditional Access policy was disabled.

## 7. SharePoint Investigation

The SharePoint failure originated from Patrick's personal laptop.

The investigation confirmed that the device was recognised by the user but was not authorised under the applicable access policy in the simulated environment.

The user was advised to use the compliant company laptop for SharePoint.

No policy exception was granted.

**Finding:** A recognised personal device does not automatically satisfy an organisation's Conditional Access requirements.

## 8. Final Recovery and Verification

Following the security investigation, the Security team approved restoring account access.

The temporary sign-in block was removed.

The required Microsoft 365 services were tested.

| Verification | Result |
|---|---|
| Password reset | Completed |
| Session revocation | Completed |
| Security approval | Confirmed |
| Temporary account block | Removed |
| Intune device compliance | Compliant |
| Teams on company laptop | Successful |
| Outlook on company laptop | Successful |
| SharePoint on company laptop | Successful |
| Personal laptop access | Blocked under existing policy |
| Security incident follow-up | Assigned to Security team |

The user's required access was restored through the authorised company device.

## 9. Evidence

The following evidence was provided during the simulated exercise.

| Reference | Description |
|---|---|
| E01 | User account and licence verification |
| E02 | Sign-in log history from 14–15 December |
| E03 | Investigation of three originating IP addresses |
| E04 | Successful password authentication and denied MFA from an unknown device |
| E05 | Account protection actions approved by Security |
| E06 | Teams AADSTS53003 authentication error |
| E07 | Conditional Access device compliance failure |
| E08 | Intune investigation identifying disabled BitLocker protection |
| E09 | Remediated device compliance and successful Teams access |
| E10 | Final access verification and security follow-up |

**Evidence limitation:** All data and investigation results were simulated. The IP addresses are reserved documentation addresses. No production Microsoft Entra, Intune or Microsoft 365 environment was modified.

## 10. Findings & Resolution

### Finding 1 – Potential Credential Compromise

A suspicious authentication attempt from an unknown device successfully passed password verification but failed because the legitimate user denied MFA.

**Resolution:** Password reset, session revocation, temporary sign-in restriction and Security escalation.

### Finding 2 – Teams Conditional Access Failure

The company laptop was registered but did not meet device compliance requirements because BitLocker protection was disabled.

**Resolution:** The IT team remediated BitLocker and verified that Intune reported the device as compliant.

### Finding 3 – SharePoint Personal Device Restriction

The personal laptop did not satisfy the applicable organisational access requirements.

**Resolution:** The existing security restriction was retained, and the user was advised to access SharePoint using the compliant company laptop.

### Final Outcome

Required Microsoft 365 access was restored through the company laptop.

The potential security incident remained subject to Security team follow-up.

**IT Support Ticket: Resolved**

## 11. Skills Practised

- Microsoft Entra sign-in log analysis
- Authentication security investigation
- Suspicious IP and device identification
- MFA incident investigation
- Password reset and session revocation procedures
- Microsoft Intune device compliance analysis
- Conditional Access troubleshooting
- Microsoft Entra device registration concepts
- BitLocker compliance troubleshooting
- Multiple-issue investigation
- IT Security escalation
- Secure access verification

## 12. Lessons Learned

- A successful password check does not mean that an entire authentication attempt succeeded.
- Unexpected MFA requests may indicate potentially compromised credentials.
- Blocking one suspicious IP address is not a substitute for securing the affected account.
- Microsoft Entra device registration and Intune compliance are different concepts.
- A registered device may still fail Conditional Access.
- Conditional Access can enforce security requirements independently of licence assignment and successful MFA.
- Disabled BitLocker protection can cause device compliance failures when required by organisational policy.
- Separate symptoms may have different technical causes.
- Previously verified information should not be repeatedly investigated unless new evidence justifies it.
- Security incidents may require continued investigation even after normal user access has been restored.

---

**Lab Type:** Scenario-Based IT Support Simulation  
**Platforms Studied:** Microsoft Entra ID / Microsoft 365 / Microsoft Intune  
**Professional Experience Claimed:** None – Practical Training Exercise
