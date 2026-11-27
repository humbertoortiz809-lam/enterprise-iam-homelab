# Phase 2 - Departmental File Sharing and Access Control

## Environment

- **Operating Systems:** Windows Server 2022 and Windows 11 Pro
- **Domain Controller:** DC01
- **Domain:** corp.home.arpa
- **Client Workstation:** CLIENT01
- **Platform:** VMware Workstation Pro

## Objective

Configure departmental network shares and implement group-based access permissions using Active Directory security groups. Validate authorized access and confirm that users cannot access resources outside of their assigned department.

## Actions Performed


- Configured CLIENT01 to use DC01 for DNS resolution.
- Verified domain controller name resolution using `nslookup`.
- Joined CLIENT01 to the Active Directory domain `corp.home.arpa`.
- Created four departmental folders under `C:\SharedFolders`.
- Configured departmental network shares.
- Configured share and NTFS permissions using departmental security groups.
- Removed the Everyone group from share permissions.
- Tested authorized and unauthorized access to departmental resources.

## Access Control Configuration

| User | Department | Security Group | NTFS Permission | Share Permission |
|---|---|---|---|---|
| James Wilson | Finance | SG_Finance | Modify | Read + Change |
| Sarah Mitchell | Legal | SG_Legal | Modify | Read + Change |
| Michael Torres | Marketing | SG_Marketing | Modify | Read + Change |
| Emily Carter | Records | SG_Records | Modify | Read + Change |

Permissions were assigned to security groups rather than individual user accounts to simplify access management.

## Verification

### Domain Authentication

Successfully authenticated domain users on CLIENT01.

### Authorized Access

Verified access to assigned departmental network shares using UNC paths such as `\\DC01\Legal`.

### Unauthorized Access

Performed cross-department access tests to verify that resource restrictions were enforced.

| User | Resource Attempted | Expected Result | Actual Result |
|---|---|---|---|
| Sarah Mitchell | `\\DC01\Finance` | Access Denied | Access Denied |
| Emily Carter | `\\DC01\Legal` | Access Denied | Access Denied |

**Result: PASS** - Departmental file sharing and group-based access controls were successfully implemented and verified through access testing.

## Security Considerations

- **Principle of Least Privilege:** Departmental users were granted Modify permissions rather than Full Control.
- **Group-Based Access Control:** Permissions were assigned to security groups to simplify future user provisioning and access changes.
- **Administrative Access:** SYSTEM and administrator permissions were retained to support system operations and management.

## Implementation Screenshots

### Figure 1 - Client DNS Configuration
Configured CLIENT01 to use DC01 as its DNS server to support Active Directory domain resolution.

<img width="1207" height="591" alt="phase2-client-dns-configuration" src="https://github.com/user-attachments/assets/71b539f2-d06c-4019-9867-4b84a89915a3" />

### Figure 2 - DNS Resolution Verification
Verified domain controller name resolution using the `nslookup` command before joining CLIENT01 to the Active Directory domain.

<img width="779" height="180" alt="phase2-dns-resolution-verification" src="https://github.com/user-attachments/assets/f5d68201-b29c-4152-be80-755dda65dbf8" />

### Figure 3 - Active Directory Domain Join
Successfully joined CLIENT01 to the `corp.home.arpa` Active Directory domain, enabling centralized authentication and domain-based administration.

<img width="1091" height="519" alt="phase2-domain-join" src="https://github.com/user-attachments/assets/76ace09e-eb02-40f7-80ce-774eb36f916e" />

### Figure 4 - Departmental Folder Creation

Created four departmental folders under `C:\SharedFolders` on DC01 to support centralized resource management and departmental access control.

<img width="850" height="671" alt="phase2-departmental-folder-creation" src="https://github.com/user-attachments/assets/97299ee1-b870-4178-b458-c1a23f593e4d" />

### Figure 5 - Advanced NTFS Permission Configuration

Configured explicit NTFS permissions for the Legal departmental folder, disabled permission inheritance, and granted the SG_Legal security group Modify access while retaining administrative and system permissions.

<img width="824" height="383" alt="phase2-share-permission-configuration" src="https://github.com/user-attachments/assets/f55246b0-02e1-4b5a-9314-fcae6c19231d" />

### Figure 6 - Share Permission Configuration

Configured share permissions for the Records departmental folder, granting the SG_Records security group Read and Change permissions without granting Full Control. Removed the Everyone group to restrict share-level access.

<img width="406" height="270" alt="phase2-records-share-permissions" src="https://github.com/user-attachments/assets/0c0cffb0-a881-4112-8791-5fd9af1ceabd" />

### Figure 7 - Authorized Access Verification

Verified successful access to the Records departmental network share from CLIENT01 and confirmed the presence and contents of the corresponding access test file on DC01.

<img width="757" height="392" alt="phase2-authorized-access-client" src="https://github.com/user-attachments/assets/26ccd99e-8196-4a6f-9356-413bced9bf77" />
<img width="788" height="413" alt="phase2-authorized-access-server" src="https://github.com/user-attachments/assets/42134baf-f685-4fd9-af49-cc2861b0887e" />

### Figure 8 - Unauthorized Access Verification

Verified that an unauthorized access attempt to the Legal departmental network share was denied, demonstrating the enforcement of group-based access restrictions and supporting the principle of least privilege.

<img width="570" height="286" alt="phase2-unauthorized-access-verification" src="https://github.com/user-attachments/assets/29ec980e-19f3-4221-836e-8502acb7e609" />
