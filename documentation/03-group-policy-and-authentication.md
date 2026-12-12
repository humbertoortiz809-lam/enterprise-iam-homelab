## Part 3 – Group Policy and Authentication Security

### Objective
Implement departmental Group Policy restrictions and domain-wide authentication policies to strengthen security and enforce administrative controls.

### Implementation
- Created and linked GPO-Finance-Restrictions to the Finance OU.
- Restricted access to Control Panel and PC Settings for Finance users.
- Configured domain-wide password and account lockout policies.
- Verified Group Policy application using `gpresult /r`.
- Validated authentication policies using `Get-ADDefaultDomainPasswordPolicy`.
- Tested account lockout enforcement and administrative account recovery.

### Authentication Policy Configuration

| Policy | Configured Value |
|---|---|
| Minimum Password Length | 12 Characters |
| Password History | 24 Passwords |
| Maximum Password Age | 42 Days |
| Minimum Password Age | 1 Day |
| Password Complexity | Enabled |
| Reversible Encryption | Disabled |
| Account Lockout Threshold | 5 Failed Attempts |
| Account Lockout Duration | 15 Minutes |
| Lockout Counter Reset | 15 Minutes |

### Results
Successfully verified departmental Group Policy enforcement, domain authentication policies, account lockout enforcement, and administrative account recovery.

### Skills Demonstrated
- Group Policy Management
- Active Directory Administration
- Authentication Security
- Account Recovery
- PowerShell Policy Verification
- Principle of Least Privilege
