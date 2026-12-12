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

## Implementation Screenshots

**Figure 1 – Finance GPO Configuration**
Finance GPO linked to the Finance OU.
<img width="823" height="503" alt="phase3-finance-gpo-link" src="https://github.com/user-attachments/assets/e39401bc-8335-47dd-a181-bce85593cd2a" />

**Figure 2 – Control Panel Access Restriction**
Control Panel access restricted for Finance user.
<img width="647" height="166" alt="phase3-control-panel-denied" src="https://github.com/user-attachments/assets/dd40f278-b42f-4dfc-89d8-90a90188d320" />

**Figure 3 – Group Policy Application Verification**
Group Policy application verified using gpresult /r.
<img width="794" height="525" alt="phase3-gpo-verification" src="https://github.com/user-attachments/assets/6d22c7cc-98fb-465f-95e6-6caa6cfb0e90" />

**Figure 4 – Default Domain Policy Configuration**
Default Domain Policy linked at the domain level.
<img width="830" height="533" alt="Screenshot 2026-12-03 143930" src="https://github.com/user-attachments/assets/737b10a7-f94e-42cf-9037-f1d361d01111" />

**Figure 5 – Domain Authentication Policy Verification**
Domain password and account lockout policies verified through PowerShell.
<img width="706" height="437" alt="phase3-domain-password-policy" src="https://github.com/user-attachments/assets/00fb4ed6-d97d-49f0-87a5-9a148c00e9ec" />

**Figure 6 – Account Lockout Enforcement**
Account lockout enforcement verified on CLIENT01.
<img width="623" height="454" alt="phase3-account-lockout-client" src="https://github.com/user-attachments/assets/d4a89e1e-60a0-41fc-9421-72b4b4eb7c95" />

