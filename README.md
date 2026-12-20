# Windows Server Lab — Active Directory for a 17-User Domain (MCSA)

Graded MCSA project from the IT Gate Academy infrastructure track: a small company domain built on Windows Server 2019 in VMware Workstation, with Windows 10 clients deployed over the network and managed by Group Policy.

**Environment:** Windows Server 2019, Windows 10, VMware Workstation
**Scope:** domain build, client deployment, policy and file services, done as part of the MCSA practical work

## What the lab contains

- One Windows Server 2019 domain controller running Active Directory Domain Services
- 17 user accounts across four departments: Managers, IT, Sales, Finance
- 10 Windows 10 clients joined to the domain
- Windows 10 deployment to new machines over the network with Windows Deployment Services
- Group Policy for USB storage blocking and a standard desktop wallpaper
- Shared folders with share and NTFS permissions, set per role
- DHCP scopes with reservations for 4 printers and 4 IP cameras

## Domain design

| Department | What was set up |
| --- | --- |
| Managers | Own OU, user accounts, security group, own shared folder with manager-level access |
| IT | Own OU, user accounts, security group, access to administrative shares |
| Sales | Own OU, user accounts, security group, own shared folder |
| Finance | Own OU, user accounts, security group, restricted folder access |

Organizational units were created per department, with user accounts and security groups inside them. Access to shared folders was granted to the department security groups rather than to individual accounts, so a user's access follows the group they belong to.

## Build steps

1. **Server build.** Windows Server 2019 installed in VMware Workstation, hostname and static IP set, server promoted to a domain controller with a new Active Directory forest.
2. **Directory structure.** Department OUs created, then user accounts (17 in total) and a security group per department. Users placed in their OU and added to their department group.
3. **Client join.** 10 Windows 10 machines joined to the domain with domain credentials, and confirmed in Active Directory Users and Computers.
4. **Deployment with WDS.** Windows Deployment Services installed and configured on the server, a Windows 10 boot and install image added, and new machines deployed over the network instead of a USB install on each one.
5. **Group Policy.** Two policies applied at domain level:
   - Removable storage: USB mass storage blocked for users
   - Desktop wallpaper: a standard company wallpaper set across the domain
6. **File services.** Shared folders created per department, with share permissions and NTFS permissions set to match the role of each group (employees vs managers).
7. **DHCP.** Scopes configured for the client network, with reservations for 4 printers and 4 IP cameras so those devices always receive the same address.

## Verification

- Domain join confirmed on all 10 clients
- Logon tested with accounts from each department
- Access to each shared folder tested with an authorised user and with an unauthorised one
- Group Policy confirmed as applied on the clients (`gpresult`), with USB storage blocked and the wallpaper in place
- A machine deployed with WDS end to end
- DHCP reservations confirmed by the addresses the printers and cameras received

## Notes

This repository documents the lab as it was completed. The virtual machine images and exported GPO backups are not included here; the README records the design, the steps taken and how each part was verified.
