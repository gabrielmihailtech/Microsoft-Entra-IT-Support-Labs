# Lab 14 – Microsoft Entra: Identity Security Investigation

**Repository:** Microsoft-Entra-IT-Support-Labs  
**Environment:** Simulated Microsoft Entra ID / Microsoft 365 / Exchange Online  
**Role:** IT Support Technician  
**Ticket:** INC-014  
**Priority:** High  
**Status:** IT Support Investigation Completed – Security Investigation Ongoing

## 1. Scenario

Rebecca Collins, an employee in the Finance Department, reported receiving multiple unexpected Microsoft Authenticator notifications.

She denied the first requests but accidentally approved a later request.

Afterwards, she noticed unusual Outlook activity and several emails in her Sent Items folder that she did not recognise.

The incident was investigated as a potential Microsoft 365 account compromise.

## 2. Objective

Investigate suspicious authentication activity, identify evidence of unauthorised account access, recommend immediate containment actions and determine whether the attacker modified mailbox settings or disclosed sensitive information.

## 3. Initial Investigation

The user’s identity was verified before examining her Microsoft Entra account.

| Check | Result |
|---|---|
| Identity verification | Successful |
| Account | Enabled at initial investigation |
| Microsoft 365 licence | Active |
| MFA | Enabled |
| Password last changed | 30 November 2026 |
| Last recognised sign-in | 17 December 2026, 08:10 |

The initial investigation focused on recent sign-in logs, source IP addresses, authentication results and unusual account activity.

## 4. Sign-in Log Investigation

| Date / Time | IP Address | Location | Authentication Result |
|---|---|---|---|
| 17 Dec, 08:10 | 192.0.2.45 | Ireland | Successful password and MFA |
| 17 Dec, 09:12 | 203.0.113.65 | Netherlands | Password accepted, MFA denied |
| 17 Dec, 09:16 | 203.0.113.65 | Netherlands | Password accepted, MFA denied |
| 17 Dec, 09:22 | 203.0.113.65 | Netherlands | Password accepted, MFA approved |
| 17 Dec, 09:35 | 203.0.113.65 | Netherlands | Outlook activity recorded |

Rebecca confirmed that she had not initiated the Netherlands sign-ins and had accidentally approved the MFA request at 09:22.

### Finding

The evidence indicated a likely successful account compromise.

The attacker appeared to possess valid credentials and obtained a successful authentication after the user unintentionally approved MFA.

## 5. Immediate Account Containment

The incident was escalated to the Security team.

The following actions were approved and completed in the simulation:

1. Temporarily blocked account sign-in.
2. Reset the user's password.
3. Revoked existing sign-in sessions.
4. Opened a high-priority security investigation.

The account remained blocked while the investigation continued.

## 6. Suspicious Email Investigation

Three unauthorised emails were identified.

| Time | Recipient | Subject | Attachment |
|---|---|---|---|
| 09:38 | external-contact@example.net | Updated Bank Details | None |
| 09:41 | finance-documents@example.org | Monthly Finance Report | Finance-December.xlsx |
| 09:44 | payroll-team@contoso.com | Urgent Payroll Update | None |

Rebecca confirmed that she had not sent these messages.

The investigation established that all three messages had been delivered.

### Identified Risks

**Potential financial fraud:** The message about updated bank details could be used to manipulate payment instructions.

**Potential data disclosure:** An internal financial document was sent to an external recipient.

**Internal phishing risk:** The payroll-related email could encourage colleagues to follow unauthorised instructions.

### Recommended Actions

- Investigate whether any bank details or payment instructions were changed.
- Alert relevant Finance and Payroll personnel.
- Determine whether any recipients acted on the suspicious emails.
- Review potential removal or containment of messages in organisational mailboxes.
- Investigate disclosure of the financial attachment with the Security team and the organisation's data-protection personnel.
- Assess reporting and notification obligations under applicable procedures.

Blocking an email address alone does not guarantee that an already delivered external message can be retrieved.

## 7. Mailbox Configuration Investigation

The investigation also examined whether unauthorised mailbox settings had been created.

| Check | Result |
|---|---|
| Suspicious Inbox Rule | Found |
| Rule name | Finance-Archive |
| Rule created | 17 December, 09:29 |
| Rule action | Forward incoming emails |
| Destination | external-audit@example.net |
| Mailbox-level forwarding | Disabled |
| Unknown MFA methods | None identified |
| Suspicious third-party app consent | None identified |

### Finding

The `Finance-Archive` Inbox Rule was created shortly after the suspicious successful sign-in.

The rule forwarded incoming messages to an unknown external address.

This represented a continuing risk of unauthorised email disclosure.

## 8. Remediation Recommendations

The IT Support investigation recommended the following actions:

1. Remove the malicious `Finance-Archive` Inbox Rule through the authorised Microsoft 365 administration process.
2. Review mailbox audit and message-trace information to determine which messages were forwarded.
3. Apply appropriate controls to suspicious external destinations.
4. Review relevant account and mailbox changes for additional persistence mechanisms.
5. Investigate the financial information already disclosed.
6. Maintain the account's temporary sign-in block until Security authorises recovery.
7. Restore normal user access only after the required security checks and approvals.

**Remediation status:** Removal of the malicious rule and the remaining impact investigation were recommended. Completion of these actions was not confirmed in the simulated evidence.

## 9. Investigation Outcome

| Area | Outcome |
|---|---|
| Suspicious sign-ins | Investigated |
| Likely successful account compromise | Identified |
| Immediate account containment | Completed |
| Password reset | Completed |
| Session revocation | Completed |
| Unauthorised sent messages | Identified |
| Internal financial information disclosure | Suspected / under investigation |
| Malicious Inbox Rule | Identified |
| Rule removal | Recommended, awaiting confirmation |
| Account restoration | Not authorised yet |
| Security investigation | Ongoing |

The IT Support investigation successfully identified the probable compromise, supported immediate account containment and highlighted evidence of unauthorised mailbox access and external email forwarding.

The account must remain restricted until the Security team completes the necessary checks and approves restoration.

## 10. Skills Practised

- Microsoft Entra sign-in log analysis
- Suspicious authentication investigation
- MFA approval and account compromise assessment
- Security incident escalation
- Account containment procedures
- Password reset and session revocation
- Microsoft 365 mailbox investigation
- Suspicious email recipient and attachment analysis
- Inbox Rule and forwarding investigation
- Potential financial fraud identification
- Data disclosure risk assessment
- Incident documentation and handover

## 11. Lessons Learned

- An MFA-enabled account can still be compromised if a malicious authentication request is approved.
- A successful authentication from an unfamiliar location requires investigation, not automatic assumptions.
- Account protection should be prioritised when successful unauthorised access is suspected.
- Resetting a password alone may not address every persistence mechanism or existing session.
- Malicious Inbox Rules can forward messages to external addresses without the user's knowledge.
- A compromised mailbox may be used for both information theft and fraudulent communications.
- Previously delivered emails and forwarded information must be investigated even after account containment.
- Blocking a suspicious destination is not equivalent to recovering disclosed information.
- IT Support and Security must coordinate incident response according to their assigned responsibilities.
- Normal account access should be restored only after the appropriate security approval.

## 12. Simulation Disclaimer

This laboratory was a scenario-based training exercise.

All names, sign-in records, IP addresses, email addresses, mailbox events and investigation findings were simulated.

The IP addresses and email domains were reserved examples used for documentation and training.

No live Microsoft Entra ID, Exchange Online or Microsoft 365 accounts were modified.

**Lab 14 Status:** Completed  
**Security Incident Status:** Open – Further Investigation Required
