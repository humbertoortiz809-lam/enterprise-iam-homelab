## Part 4 – Security Auditing, Authentication Investigation, and Remote Administration

### Objective
Investigate authentication activity, validate account lockout enforcement, perform administrative account recovery, and establish remote event log access between a domain controller and a domain-joined workstation.

### Implementation
- Intentionally triggered an account lockout through failed authentication attempts.
- Investigated and correlated Windows Security events between DC01 and CLIENT01.
- Identified the affected user, originating workstation, logon type, and authentication failure codes.
- Performed administrative account recovery through Active Directory Users and Computers.
- Verified successful authentication following account recovery.
- Configured remote Event Viewer access from DC01 to CLIENT01.
- Diagnosed and remediated firewall-related connectivity issues.

### Security Event Analysis

| Event ID | System | Description |
|---|---|---|
| 4740 | DC01 | User account locked out |
| 4625 | CLIENT01 | Failed authentication attempt |
| 4767 | DC01 | User account unlocked by administrator |
| 4624 | CLIENT01 | Successful interactive authentication |

### Authentication Investigation

Analysis of Event ID 4625 identified the following authentication details:

| Attribute | Value |
|---|---|
| Affected Account | CORP\jwilson |
| Originating Workstation | CLIENT01 |
| Logon Type | 2 – Interactive |
| Status Code | 0xC000006D |
| Substatus Code | 0xC000006A |
| Failure Reason | Incorrect password |

### Remote Administration and Troubleshooting

Initial attempts to remotely access CLIENT01 security logs from DC01 were unsuccessful.

| Diagnostic Command | Result |
|---|---|
| `Resolve-DnsName CLIENT01` | Successful DNS resolution |
| `ping CLIENT01` | 100% packet loss |
| `Test-NetConnection CLIENT01 -Port 135` | TCP connection successful |

Further investigation identified disabled Remote Event Log Management inbound firewall rules on CLIENT01.

### Remediation
- Enabled Remote Event Log Management rules for the Domain firewall profile:
  - NP-In
  - RPC
  - RPC-EPMAP
- Maintained disabled rules for Private and Public firewall profiles.
- Restricted the NP-In rule to the domain controller's IP address.
- Successfully established remote Event Viewer connectivity and retrieved authentication events.

### Results
Successfully investigated authentication failures, correlated security events across systems, restored user account access, and established remote security event log administration.

### Skills Demonstrated
- Windows Security Event Log Analysis
- Authentication Investigation
- Active Directory Account Recovery
- Security Event Correlation
- Remote System Administration
- DNS and RPC Troubleshooting
- Windows Defender Firewall Management
- Principle of Least Privilege

## Implementation Screenshots

### Figure 1 - Account Lockout (Event ID 4740)
Verification of account lockout policy enforcement for jwilson, identifying CLIENT01 as the originating workstation.
<img width="848" height="517" alt="phase4-event4740-account-lockout" src="https://github.com/user-attachments/assets/9f1bf686-0749-41d9-add4-13196170c119" />

### Figure 2 - Administrative Account Unlock (Event ID 4767)
Verification of account recovery performed by CORP\Administrator on the affected user account.
<img width="860" height="523" alt="phase4-event4767-account-unlock" src="https://github.com/user-attachments/assets/441d98fb-dc22-409e-ba5f-b2966335ae58" />

### Figure 3 - Successful Authentication (Event ID 4624)
Verification of successful interactive authentication on CLIENT01 following administrative account recovery.
<img width="793" height="474" alt="phase4-event4624-successful-logon" src="https://github.com/user-attachments/assets/91744216-ef33-4766-8f70-78a8ddf84102" />

### Figure 4 - Remote Event Log Management Firewall Rules
Verification of enabled Domain-profile inbound firewall rules supporting remote event log access.
<img width="965" height="571" alt="Screenshot 2026-12-11 191917" src="https://github.com/user-attachments/assets/345508e6-5d81-4aeb-b557-183ed430ccd4" />

### Figure 5 - Remote Security Event Investigation (Event ID 4625)
Successful retrieval and analysis of CLIENT01 security events remotely from DC01, identifying a failed interactive logon caused by an incorrect password.

<img width="878" height="581" alt="phase4-remote-event-4625-verification" src="https://github.com/user-attachments/assets/b425d473-33a3-4613-bd25-45c2fa968699" />
