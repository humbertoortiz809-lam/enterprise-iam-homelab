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
