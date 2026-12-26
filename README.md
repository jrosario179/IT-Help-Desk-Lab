# IT Help Desk Home Lab | Active Directory, Jira & Action1

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-0078D6?logo=windows)
![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-blue)
![Action1](https://img.shields.io/badge/Action1-Endpoint_Management-green)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Virtualization-183A61?logo=virtualbox)
![Jira](https://img.shields.io/badge/Jira-Service_Management-0052CC)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

**Author:** Jeffrey Rosario  
**Certifications:** CompTIA Security+  
**Project Type:** IT Support | Systems Administration | Cybersecurity  
**Environment:** Oracle VirtualBox  
**Project Status:** Complete (10/10 Modules)

[GitHub Profile](https://github.com/jrosario179) • [Wazuh SOC Home Lab](https://github.com/jrosario179/Wazuh-SOC-Home-Lab)

## Full Technical Report

[Download the complete technical report (Word)](docs/IT-Help-Desk-Lab-Final.docx)

43 pages of technical documentation covering all 10 lab modules, including 102 figures and troubleshooting evidence.
---

## Project Overview

**Start here** · [Investigate three Jira tickets](cases/09-jira-service-management.md) · [Compare two users’ desktop policies](cases/08-group-policy.md) · [Review the Action1 deployment](cases/10-action1-deployment.md)

I built a virtualized enterprise IT environment to develop practical experience in help desk support, Windows system administration, identity and access management, network troubleshooting, and endpoint security.

The environment consists of a Windows Server 2022 domain controller and a domain-joined Windows 11 workstation. I used this environment to simulate common technical support requests, investigate access issues, configure security policies, and manage endpoints using Action1.

Throughout this project, I documented configurations, troubleshooting procedures, administrative decisions, and verification results using screenshots and individual support cases.

The objective is to demonstrate the practical responsibilities of a Tier 1 Help Desk Technician, IT Support Specialist, and Junior Systems Administrator.

---

## Table of Contents

- [Technical Skills](#technical-skills)
- [Lab Environment](#lab-environment)
- [Network Architecture](#network-architecture)
- [Project Progress](#project-progress)
- [Help Desk Support Cases](#help-desk-support-cases)
- [Active Directory Administration](#active-directory-administration)
- [Network Troubleshooting](#network-troubleshooting)
- [Group Policy Management](#group-policy-management)
- [Identity and Access Management](#identity-and-access-management)
- [File Sharing and Permissions](#file-sharing-and-permissions)
- [Endpoint Management with Action1](#endpoint-management-with-action1)
- [Windows 11 Disk Expansion](#windows-11-disk-expansion)
- [Commands and Tools](#commands-and-tools)
- [Key Lessons Learned](#key-lessons-learned)
- [Future Improvements](#future-improvements)
- [References](#references)

---

## Technical Skills

| Category | Skills Demonstrated |
|---|---|
| Active Directory | Domain deployment, user creation, account administration, security groups |
| Windows Administration | Windows Server 2022, Windows 11, domain integration |
| Identity and Access Management | Account lockouts, account disablement, logon restrictions, group-based access |
| Group Policy | Password policies, account lockout policies, domain policy configuration, OU targeting and user policy verification |
| Networking | IPv4 addressing, DNS configuration, connectivity testing, firewall troubleshooting |
| File Services | SMB file sharing, NTFS permissions, network drive mapping |
| Endpoint Management | Action1 agent deployment, endpoint inventory, device monitoring |
| Vulnerability Management | Vulnerable software identification and endpoint security assessment |
| Patch Management | Update deployment configuration, automation, approval and reboot settings |
| Virtualization | Oracle VirtualBox, virtual networking, virtual machine configuration |
| Disk Management | GPT partition layout, recovery partition relocation, NTFS volume expansion |
| System Recovery | VirtualBox snapshots, BitLocker status checks, Windows Recovery Environment verification |
| Troubleshooting | Problem identification, investigation, remediation and verification |
| Service management | Jira queues, prioritization, internal notes, customer replies and resolution tracking |
| Documentation | Technical reporting, screenshot evidence and support case documentation |

---

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Pro |
| Domain Name | jrosa.com |
| Domain Controller | NY-DC-01 |
| Client Workstation | DESKTOP-535P71G |
| Domain Controller IP | 10.0.2.10 |
| Client IP | 10.0.2.11 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.2.1 |
| DNS Server | 10.0.2.10 |
| Endpoint Management | Action1 |
| Directory Services | Active Directory Domain Services |
| File Sharing Protocol | SMB |

### Tools and Technologies

- Windows Server Manager
- Active Directory Users and Computers (ADUC)
- Active Directory Domain Services (AD DS)
- Group Policy Management Console (GPMC)
- Windows Defender Firewall
- Windows PowerShell
- Command Prompt
- Jira Service Management and Windows Event Viewer
- Windows Task Manager
- Action1 Endpoint Management
- GParted Live and DiskPart
- BitLocker and Windows Recovery Environment (WinRE)
- Oracle VirtualBox

---

## Network Architecture

```mermaid
flowchart TD
    Internet["Internet"]
    Action1["Action1 Cloud Console"]

    subgraph Lab["Oracle VirtualBox - 10.0.2.0/24"]
        Gateway["Default Gateway - 10.0.2.1"]
        DC["NY-DC-01 - Windows Server 2022 - 10.0.2.10"]
        Client["Windows 11 Pro - 10.0.2.11"]
        AD["Active Directory and DNS"]
        GPO["Group Policy"]
        SMB["SMB File Services"]

        Gateway --- DC
        Gateway --- Client
        DC --- AD
        DC --- GPO
        DC --- SMB
        Client <-->|Domain Authentication and File Access| DC
    end

    Internet --- Gateway
    DC <-->|Action1 Agent| Action1
    Client <-->|Action1 Agent| Action1
```

The domain controller provides centralized authentication, DNS resolution, Group Policy management, and file services.

The Windows 11 workstation serves as an employee endpoint for testing domain authentication, account restrictions, network connectivity, and shared resource access.

Action1 provides centralized endpoint visibility and patch management capabilities for the enrolled server and workstation.

---

## Project Progress

| Module | Lab Activity | Status |
|---|---|---|
| 01 | Virtual machine and Windows Server deployment | ✅ Completed |
| 02 | Active Directory installation and domain configuration | ✅ Completed |
| 03 | Guest Additions and Active Directory user creation | ✅ Completed |
| 04 | Windows 11 installation and domain integration | ✅ Completed |
| 05 | Group Policy, password policies and account lockouts | ✅ Completed |
| 06 | Action1 patch management, reporting and auditing | ✅ Completed |
| 07 | File sharing, NTFS permissions and security groups | ✅ Completed |
| 08 | Group Policy and desktop experience management | ✅ Completed |
| 09 | Jira Service Management, account recovery, permissions and onboarding | ✅ Completed |
| 10 | Action1 discovery, endpoint deployment and update verification | ✅ Completed |

**Overall Progress:** 100%

---

## Help Desk Support Cases

Each support case contains a detailed investigation, configuration evidence, troubleshooting steps, and verification results.

| Case | Support Request | Outcome |
|---|---|---|
| [01 - Network Connectivity](cases/01-network.md) | Workstation connectivity and domain integration issues | Configured firewall access and verified domain membership |
| [02 - Sign-in Troubleshooting](cases/02-sign-in.md) | User unable to authenticate correctly | Investigated local versus domain authentication and logon restrictions |
| [03 - Account Recovery](cases/03-recovery.md) | Employee locked out after failed authentication attempts | Unlocked the account and verified successful authentication |
| [04 - Employee Offboarding](cases/04-offboarding.md) | Disable access for a departing employee | Disabled the account and reviewed remaining group memberships |
| [05 - Endpoint Management](cases/05-action1.md) | Assess endpoint security and update compliance | Verified agent connectivity, reviewed vulnerabilities and exported an asset inventory |
| [06 - Shared Folder Access](cases/06-file-sharing.md) | Provide department-specific access to shared resources | Configured group-based permissions, mapped a network drive and verified folder access |
| [07 - Windows 11 Disk Expansion](cases/07-disk-expansion.md) | Why did C: stay at 18.84 GB after I expanded the virtual disk to 80 GB? | Moved the recovery partition, extended C: to 79 GB and verified that Windows Recovery remained enabled. |
| [08 - Group Policy Scope](cases/08-group-policy.md) | How did the Employees OU affect the same workstation for two users? | Of the two accounts tested, only Marc received the Control Panel restriction, limited power menu and assigned wallpaper. |
| [09 - Jira Service Management](cases/09-jira-service-management.md) | Two access incidents and a new hire request | Restored Kevin’s sign-in and folder access, then provisioned and tested Daniel’s account. |
| [10 - Action1 Deployment](cases/10-action1-deployment.md) | Can I manage both domain endpoints from one console? | Targeted both devices and verified the Windows 11 update and reboot log. |

### Jira ticket walkthroughs

I used one Jira account to simulate employees, HR and the service desk. Each ticket pairs the customer’s request with the technical checks I used to decide when to resolve it.

| Ticket | Decisive check | Resolution |
|---|---|---|
| [IT-1 · Account lockout](cases/09-jira-service-management.md#it-1-account-lockout) | Event 4740 identified Kevin’s workstation. A fresh sign-in confirmed recovery. | Fixed |
| [IT-2 · Folder access](cases/09-jira-service-management.md#it-2-folder-access) | TCP 445 was reachable. I traced the denial to group membership and tested a disposable file. | Fixed |
| [IT-3 · Employee onboarding](cases/09-jira-service-management.md#it-3-employee-onboarding) | Daniel’s policy report showed both the expected user policy and Tech membership. | Done |

---

## Active Directory Administration

### Domain Deployment

I installed and configured Active Directory Domain Services on Windows Server 2022 and promoted the server to a domain controller.

The domain provides centralized management of users, computers, authentication, and security policies.

### Administrative Tasks Completed

- Installed Active Directory Domain Services.
- Configured the `jrosa.com` domain.
- Created domain user accounts.
- Joined a Windows 11 workstation to the domain.
- Verified computer objects in Active Directory.
- Configured user account restrictions.
- Created security groups.
- Managed group membership.
- Disabled and re-enabled domain accounts.
- Investigated and resolved account lockouts.

### Domain Join Verification

![Domain Join](evidence/join.png)

*Windows 11 successfully joined the jrosa.com domain.*

![Active Directory Computer Object](evidence/computer.png)

*Verification of the workstation computer object within Active Directory.*

[View Full Investigation](cases/01-network.md)

---

## Network Troubleshooting

### Scenario

During the initial configuration, I encountered connectivity issues between the Windows Server 2022 domain controller and the Windows 11 workstation.

The workstation was able to communicate with the server, but the server could not successfully ping the workstation.

### Investigation

- Reviewed IPv4 addressing.
- Verified subnet configuration.
- Checked DNS settings.
- Performed ICMP connectivity tests.
- Investigated Windows Firewall restrictions.
- Configured an inbound firewall rule.

### Resolution

I created an inbound ICMPv4 firewall rule allowing echo requests from the lab subnet.

```powershell
New-NetFirewallRule -DisplayName "Allow Lab Ping" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow -RemoteAddress 10.0.2.0/24
```

### Supporting Evidence

![Network Connectivity](evidence/ping.png)

*Connectivity testing between the workstation and domain controller.*

![Firewall Configuration](evidence/firewall.png)

*PowerShell configuration of the inbound firewall rule.*

### Outcome

Bidirectional connectivity was restored during retesting, and the Windows 11 workstation successfully joined the domain.

[View Full Investigation](cases/01-network.md)

---

## Group Policy Management

### Desktop policies by user

I linked **User Desktop Restrictions** to the Employees organizational unit and checked each account with `gpresult /scope user /r`. On the same Windows 11 workstation, Marc received the restriction and Kevin retained access.

| Marc · Employees OU | Kevin · Users container |
|---|---|
| ![Windows blocked Marc from opening Control Panel](evidence/gpo08-blocked.png) | ![Kevin opened Control Panel](evidence/gpo08-allowed.png) |

Marc’s Start power menu showed only **Lock**. Kevin still had **Shut down** and **Restart**. I also assigned a penguin wallpaper through NETLOGON using the **Center** style. Kevin kept his original coastal image.

[View the policy settings and compare both desktops in Case 08](cases/08-group-policy.md)

I used the Group Policy Management Console to configure and investigate domain-wide password and authentication policies.

### Configured Policies

| Policy | Configuration |
|---|---|
| Maximum Password Age | 90 days |
| Account Lockout Threshold | 3 invalid authentication attempts |
| Account Lockout Duration | Effective value pending verification |
| Domain Policy Link | Enabled and enforced |

### Password Policy

![Maximum Password Age](evidence/age.png)

*Configuration of the maximum password age within the Default Domain Policy.*

### Account Lockout Policy

![Account Lockout Threshold](evidence/threshold.png)

*Configuration of the account lockout threshold.*

### Policy Verification

I used domain account queries to review password expiration dates and account restrictions.

```cmd
net user marc /domain
```

The password expiration date changed consistently with the configured 90-day maximum password age.

These settings were configured for training and testing purposes.

[View Full Investigation](cases/03-recovery.md)

---

## Identity and Access Management

### Scenario 1 - Authentication Troubleshooting

I investigated unsuccessful authentication attempts involving local and domain accounts.

The investigation required identifying which authentication source Windows was using.

| Account Format | Authentication Source |
|---|---|
| `.\Jeff` | Local workstation |
| `DESKTOP-535P71G\kevin` | Local workstation |
| `JROSA\Kevin` | Active Directory domain |

![Local Account Authentication](evidence/local.png)

*Investigation of the authentication source selected during Windows sign-in.*

### Scenario 2 - Logon Hour Restrictions

I reviewed and tested user logon restrictions through Active Directory.

![Logon Restrictions](evidence/restricted.png)

*Windows preventing authentication due to configured logon hours.*

![Successful Domain Login](evidence/session.png)

*Verification of a successful domain user session.*

[View Full Investigation](cases/02-sign-in.md)

### Scenario 3 - Account Lockout and Recovery

I simulated repeated failed authentication attempts using Kevin's domain account.

Windows enforced the configured account lockout policy, preventing further authentication.

#### Remediation

1. Located Kevin's account in Active Directory.
2. Reviewed the account status.
3. Confirmed the lockout.
4. Unlocked the domain account.
5. Retested authentication.
6. Verified successful sign-in.

| Account Locked | Account Recovery |
|---|---|
| ![Locked Account](evidence/lockout.png) | ![Account Unlocked](evidence/unlock.png) |

![Successful Authentication](evidence/welcome.png)

*Successful authentication following administrative account recovery.*

[View Full Investigation](cases/03-recovery.md)

### Scenario 4 - Employee Offboarding

I simulated an employee departure using Marc's domain account.

#### Administrative Actions

- Disabled the employee's Active Directory account.
- Tested authentication following account disablement.
- Verified that Windows prevented sign-in.
- Reviewed remaining Remote Desktop group membership.
- Identified additional access cleanup requirements.

![Disabled Account](evidence/disabled.png)

*Authentication denied following account disablement.*

Marc's account was subsequently re-enabled for the file-sharing exercise.

[View Full Investigation](cases/04-offboarding.md)

---

## File Sharing and Permissions

### Objective

Provide an employee with access to a department-specific shared folder while restricting access to its parent share.

### File Server Configuration

| Property | Value |
|---|---|
| File Server | NY-DC-01 |
| Parent Directory | `C:\Shares\JeffTech` |
| Department Directory | `C:\Shares\JeffTech\Tech` |
| Parent Share | `\\NY-DC-01\JeffTech` |
| Department Share | `\\NY-DC-01\Tech` |
| Mapped Drive | Z: |
| Security Group | JROSA\Tech |
| Test User | Marc |
| Protocol | SMB |

### Configuration Process

1. Created an SMB share using Windows Server Manager.
2. Configured individual NTFS permissions.
3. Removed Marc's direct access to the parent directory.
4. Shared the Tech department folder separately.
5. Tested folder access from the Windows 11 workstation.
6. Mapped the department share as a network drive.
7. Created a global security group in Active Directory.
8. Added Marc to the Tech security group.
9. Replaced individual permissions with group-based permissions.
10. Retested folder access.

### Security Group Configuration

| Security Group Creation | Group Membership |
|---|---|
| ![Tech Security Group](evidence/tech-group.png) | ![Marc Group Membership](evidence/tech-member.png) |

### NTFS and Sharing Permissions

![Sharing Permissions](evidence/tech-sharing.png)

*Read/Write access assigned to the Tech security group through the sharing wizard.*

![NTFS Permissions](evidence/tech-ntfs.png)

*Advanced NTFS permissions configured for the Tech security group.*

Case 06 used Full Control. In [IT-2](cases/09-jira-service-management.md#it-2-folder-access), I reduced the Tech group’s NTFS rights to Modify and tested file operations as Kevin.

### Access Validation

| Resource | Result |
|---|---|
| `\\NY-DC-01\JeffTech` | ❌ Access Denied |
| `\\NY-DC-01\Tech` | ✅ Access Granted |
| Mapped Network Drive Z: | ✅ Connected |
| Access Following Group Assignment | ✅ Verified |
| File Creation and Modification | Tested as Kevin in IT-2 |

| Restricted Parent Share | Authorized Department Share |
|---|---|
| ![Access Denied](evidence/jefftech-denied.png) | ![Access Granted](evidence/tech-open.png) |

### Network Drive Mapping

I verified the mapped network drive using the following command.

```cmd
net use
```

![Mapped Network Drive](evidence/tech-mapping.png)

*Confirmation of the Tech network share mapped to drive Z:.*

### Group-Based Access Verification

![Group Access Verification](evidence/tech-retest.png)

*Successful folder access after replacing Marc's individual permissions with security group membership.*

### Key Takeaway

Managing access through Active Directory security groups simplifies permission administration, employee onboarding, role changes, and offboarding.

[View Full Investigation](cases/06-file-sharing.md)

---

## Endpoint Management with Action1

### Objective

Deploy an endpoint management agent and assess centralized patch management, vulnerability management, asset inventory, and reporting capabilities.

### Agent Deployment

I installed the Action1 agent on the Windows Server 2022 domain controller.

I verified that the endpoint agent was running locally and confirmed that the server appeared in the Action1 management console.

![Action1 Agent](evidence/process.png)

*Action1 endpoint agent running in Windows Task Manager.*

### Asset Management

I reviewed endpoint inventory information through the Action1 console.

| Endpoint Property | Observed Value |
|---|---|
| Endpoint Name | NY-DC-01.jrosa.com |
| Operating System | Windows Server 2022 |
| Connection Status | Connected |
| Endpoint Group | New Endpoints |
| Missing Updates | Up-to-date |
| Vulnerable Software | None reported |
| Reboot Required | No |

These results reflect the server's status at the time of assessment.

![Endpoint Inventory](evidence/inventory.png)

*Managed endpoint inventory and reporting options.*

### Vulnerability Management

I explored Action1's vulnerability management capabilities, including:

- Endpoint vulnerability visibility.
- Vulnerable software identification.
- Missing security updates.
- Endpoint update compliance.
- Remediation and deployment options.

### Patch Management

I configured a one-time update deployment automation and reviewed the available approval, scheduling, and restart options.

| Setting | Lab Configuration |
|---|---|
| Automation | Deploy Updates: All |
| Execution Frequency | Run once |
| Execution Time | Run now |
| Approval Requirement | Not required |
| Deployment Delay | 0 days |
| Automatic Reboot | If required |
| User Notification | Enabled |
| Reboot Notification Timeout | 1 hour |

![Update Configuration](evidence/approval.png)

*Update approval and reboot configuration.*

![Automation Schedule](evidence/schedule.png)

*One-time update deployment configuration.*

![Automation Execution](evidence/job.png)

*Automation initiated and waiting for the endpoint to execute.*

The initial server-only exercise captured a pending job. The console reported that the server was already up to date at that point.

### Reporting and Asset Auditing

I generated and exported a Managed Endpoints inventory report in HTML format for documentation and auditing purposes.

![Exported Inventory](evidence/export.png)

*Exported endpoint inventory stored in the Audits directory.*

[View Full Investigation](cases/05-action1.md)

---

### Extending Action1 to Windows 11

I configured Active Directory discovery for `jrosa.com` and targeted the domain controller and workstation in one update job. The workstation recorded a successful reboot at 7:56 PM. The overall job completed at 8:08 PM. The server’s individual result remains unverified.

![Both endpoints connected and selected in Action1](evidence/case-10/06-targets.png)

[Review the deployment timeline and endpoint results](cases/10-action1-deployment.md)

---

## Windows 11 Disk Expansion

I encountered this issue on my lab workstation outside the ten training modules. Even after I expanded the virtual disk to 80 GB, Windows showed just **125.3 MB free** on C: after cleanup.

### Diagnosis

DiskPart showed that Windows recognized the larger disk. The recovery partition sat between C: and 60.29 GiB of unallocated space. Windows needed that space directly after C: to extend the volume.

### Resolution

I checked BitLocker and Windows Recovery, took a VirtualBox snapshot and started GParted Live through the UEFI Boot Manager. I corrected the GPT layout and moved the recovery partition to the end of the disk. Back in Windows, I used DiskPart to extend C:.

| Before the move | After the move |
|---|---|
| ![Recovery partition between C: and the unallocated space](evidence/disk07-before.png) | ![Free space immediately after the Windows partition](evidence/disk07-after.png) |

### Verification

DiskPart reported a healthy **79 GB** boot volume, up from **18.84 GB**. I ran `reagentc /info` and confirmed that Windows Recovery remained enabled on partition 4.

![DiskPart reports a healthy 79 GB C: drive and Windows Recovery is enabled on partition 4](evidence/disk07-result.png)

[View Full Investigation](cases/07-disk-expansion.md)

---

## Commands and Tools

The following commands are relevant to the troubleshooting and administration performed throughout the lab.

| Command | Purpose |
|---|---|
| `ipconfig` | Review network configuration |
| `ipconfig /all` | Review detailed network and DNS information |
| `ping` | Test network connectivity |
| `net user` | Review local user accounts |
| `net user marc /domain` | Review domain account information |
| `net use` | Verify network connections and mapped drives |
| `New-NetFirewallRule` | Configure Windows Firewall rules |
| `net accounts /domain` | Verify domain password and lockout policies |
| `Test-NetConnection NY-DC-01 -Port 445` | Test TCP connectivity to the SMB service |
| `Get-SmbShare` and `Get-SmbShareAccess` | Match share names to local paths and review access rules |
| `whoami` | Identify the current authenticated user |
| `gpupdate /force` | Refresh Group Policy settings |
| `gpresult /scope user /r` | Compare applied user policies across domain accounts |
| `gpresult /r` | Review applied Group Policy settings |
| `fsutil volume diskfree C:` | Measure free space inside the Windows volume |
| `manage-bde -status C:` | Check BitLocker encryption, protection and lock status |
| `reagentc /info` | Check the Windows Recovery status and partition location |
| `list disk`, `list volume`, `list partition` | Compare disk capacity, volume size and partition order in DiskPart |
| `extend` | Expand the selected DiskPart volume into adjacent unallocated space |

---

## Key Lessons Learned

### Troubleshooting

- When a virtual disk grows but C: stays the same size, check where the unallocated space sits before deleting files.
- Successful connectivity in one direction does not guarantee bidirectional communication.
- Firewall configurations can affect connectivity even when IP settings are correct.
- Authentication errors require reviewing the exact Windows error message before taking corrective action.
- Account lockouts, disabled accounts, and logon restrictions require different administrative responses.

### Security and Access Management

- Group-based permissions simplify access management.
- Share permissions and NTFS permissions must both be considered when evaluating network access.
- Disabling an account is one component of the employee offboarding process.
- Existing group memberships should also be reviewed during offboarding.
- Administrative access should follow the principle of least privilege.

### Endpoint Management

- Centralized management improves endpoint visibility.
- Asset inventories support security assessments and IT documentation.
- Patch deployment requires consideration of approval policies, scheduling, and reboot requirements.
- Automation results should be verified before recording successful remediation.

### Documentation

- Screenshots provide evidence of administrative actions.
- Troubleshooting should include verification after remediation.
- Technical documentation should distinguish completed actions from pending validation.

---

## Future Improvements

- [ ] Check the server’s individual deployment result and refresh both endpoint inventories.
- [ ] Use a dedicated Deployer service account with scoped permissions.

- [ ] Compare Windows Settings access for Marc and Kevin.
- [ ] Test additional department-based security groups.
- [x] Verify file creation and modification permissions with Kevin.
- [x] Compare Kevin’s access before and after restoring Tech membership.
- [ ] Configure and verify file access auditing.
- [ ] Verify effective domain account lockout settings.
- [ ] Investigate CVE-based vulnerability management.

---

## Repository Structure

| Directory | Description |
|---|---|
| [cases](cases/) | Individual help desk investigations and troubleshooting documentation |
| [evidence](evidence/) | Screenshots of configurations, testing and verification |
| [README.md](README.md) | Main project overview and technical documentation |

---

## Related Projects

### [Wazuh SOC Home Lab](https://github.com/jrosario179/Wazuh-SOC-Home-Lab)

A cybersecurity monitoring and incident investigation environment demonstrating:

- SIEM deployment and administration.
- Windows and Linux endpoint monitoring.
- Sysmon integration.
- Security event investigation.
- SSH authentication analysis.
- File integrity monitoring.
- Custom detection rules.
- Automated active response.
- Incident reporting.

Together, these projects demonstrate practical experience across IT support, systems administration, endpoint management, and security operations.

---

## References

This project was developed while following the **Kevtech IT Support Helpdesk Lab 2025** training series.

- [Kevtech IT Support](https://www.youtube.com/@KevtechITSupport)
- [Microsoft Learn](https://learn.microsoft.com/)
- [Action1](https://www.action1.com/)
- [Oracle VirtualBox](https://www.virtualbox.org/)

All configurations, troubleshooting exercises, screenshots, and documented results were performed within my personal virtual lab environment.

---

## Disclaimer

This project was conducted in an isolated training environment using simulated employee accounts and virtual machines. The configurations were selected for educational purposes and may differ from production security requirements.

---

**Jeffrey Rosario**  
CompTIA Security+  
IT Support | Systems Administration | Cybersecurity

[GitHub Profile](https://github.com/jrosario179)
