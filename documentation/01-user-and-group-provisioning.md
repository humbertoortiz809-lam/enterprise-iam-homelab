# Phase 1 - Active Directory User and Group Provisioning

**Environment:** Windows Server 2022  
**Domain Controller:** DC01  
**Domain:** corp.home.arpa  
**Platform:** VMware Workstation Pro

## Objective

Configure departmental organizational units, provision user accounts, and establish security group memberships to support role-based access administration.

## Actions Performed

- Created four departmental organizational units (OUs): Finance, Legal, Marketing, and Records.
- Provisioned one user account within each departmental OU.
- Created a corresponding global security group for each department.
- Assigned each user to their respective departmental security group.

## Verification

Opened Active Directory Users and Computers (ADUC) and inspected each security group's Members tab.

Confirmed the following group memberships:

| User | Department | Security Group |
|---|---|---|
| James Wilson | Finance | SG_Finance |
| Sarah Mitchell | Legal | SG_Legal |
| Michael Torres | Marketing | SG_Marketing |
| Emily Carter | Records | SG_Records |

**Result: PASS** - All four departmental group memberships verified.

## Security Considerations

- Group membership was configured to support group-based access administration.
- Resource-level permissions had not yet been assigned or tested during this phase. These were addressed in Phase 2.

## Implementation Screenshots

Configuration and verification screenshots will be added to this section.
