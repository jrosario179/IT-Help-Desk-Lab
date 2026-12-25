# Case 09 · Jira Service Management

[Lab overview](../README.md) · [IT-1](#it-1-account-lockout) · [IT-2](#it-2-folder-access) · [IT-3](#it-3-employee-onboarding)

I handled three requests on a Windows 11 workstation joined to `jrosa.com`. Kevin’s two tickets sounded similar, but the first required account recovery and the second required a permissions review. Daniel’s onboarding gave me a chance to test both desktop policy and file access with a new account.

| Ticket | Request type | Validation | Jira outcome |
|---|---|---|---|
| IT-1 | Get IT help | Kevin signed in again | Resolved · Fixed |
| IT-2 | Get IT help | Kevin could work with a test file | Resolved · Fixed |
| IT-3 | Onboard new employees | Daniel received the employee policy and opened Tech | Resolved · Done |

**Lab scope.** I used one Jira account for the requester and technician roles. HR requests, employee replies, identity checks and management approval were simulated. The Windows and Active Directory tests ran in VirtualBox. I kept each ticket at Medium priority and separated internal investigation notes from customer updates.

## IT-1 Account lockout

Kevin reported a lockout after several sign-in attempts, with a meeting in 30 minutes. I acknowledged the impact, documented a simulated identity check and inspected the Account tab in Active Directory Users and Computers.

**What the logs established.** On `NY-DC-01`, Security event **4740** identified `JROSA\Kevin` and the caller `DESKTOP-535P71G`, matching the ticket. I found no matching 4771 on the server or 4625 on the workstation for this incident. The lockout was confirmed. The explanation for the failed attempts came from the simulated user report.

**Recovery.** I unlocked the account, signed in with the existing credentials and verified `jrosa\kevin` with `whoami`. I requested confirmation before resolving the ticket. When the resolution picker returned no matches, I checked the Jira resolution list and used **Fixed**.

![The caller matches the reported workstation](../evidence/case-09/it-1/09-caller.png)

<details>
<summary>Review the remaining 16 screenshots for IT-1</summary>

1. [Windows reports Kevin’s account lockout](../evidence/case-09/it-1/01-lockout.png)
1. [Employee request with the lockout screenshot attached](../evidence/case-09/it-1/02-request.png)
1. [IT-1 arrives in the agent view at Medium priority](../evidence/case-09/it-1/03-triage.png)
1. [Customer acknowledgment and assignment](../evidence/case-09/it-1/04-acknowledgement.png)
1. [Internal assessment of impact and urgency](../evidence/case-09/it-1/05-assessment.png)
1. [Simulated identity check recorded separately](../evidence/case-09/it-1/06-verification.png)
1. [Active Directory shows the locked account](../evidence/case-09/it-1/07-account.png)
1. [Security event 4740 identifies the affected account](../evidence/case-09/it-1/08-event-4740.png)
1. [Investigation note records the limits of the logs](../evidence/case-09/it-1/10-findings.png)
1. [Unlock selected in Active Directory](../evidence/case-09/it-1/11-unlock.png)
1. [The new Windows session runs as JROSA\Kevin](../evidence/case-09/it-1/12-session.png)
1. [Remediation recorded without a password reset](../evidence/case-09/it-1/13-validation.png)
1. [Request for a sign-in retest](../evidence/case-09/it-1/14-retest.png)
1. [Simulated employee confirms restored access](../evidence/case-09/it-1/15-confirmation.png)
1. [Available Jira resolution values](../evidence/case-09/it-1/16-resolutions.png)
1. [IT-1 resolved as Fixed](../evidence/case-09/it-1/17-fixed.png)

</details>

## IT-2 Folder access

Kevin could sign in, but Windows denied access to `\\NY-DC-01\Tech`. I reproduced the issue by removing his Tech membership in the lab. I then worked through the checks a technician would use to isolate the cause.

| Check | Result | Decision |
|---|---|---|
| `whoami` and `ping NY-DC-01` | Kevin’s session reached 10.0.2.10 with no packet loss | Test the file service separately |
| `Test-NetConnection NY-DC-01 -Port 445` | TCP connection succeeded | Check access rules |
| `Get-SmbShare` | Tech maps to `C:\Shares\JeffTech\Tech` | Inspect the direct Tech share as well as JeffTech |
| `Get-SmbShareAccess -Name Tech` | Everyone had Full at the share level | Review NTFS permissions |
| Security tab and Member Of | Tech had NTFS Full Control. Kevin belonged only to Domain Users. | Confirm authorization before restoring membership |

**Why access failed.** A network request must pass both the share and NTFS checks. Kevin lacked the group membership that granted access to the folder. Granting additional share permissions would have left that gap in place.

**Change and retest.** After simulated manager approval for Kevin’s access, I restored his Tech membership. As a separate lab change, I reduced the Tech group’s NTFS rights to **Modify**. This affected every member, so in production I would obtain the folder owner’s approval for that change separately. After signing out and back in, I created, edited, saved and deleted `access-test.txt`. I recorded the retest and simulated confirmation before selecting **Fixed**.

![Modify selected with Full Control cleared](../evidence/case-09/it-2/15-modify.png)

<details>
<summary>Review the remaining 22 screenshots for IT-2</summary>

1. [Windows denies access to the Tech share](../evidence/case-09/it-2/01-denied.png)
1. [Kevin reports the folder problem](../evidence/case-09/it-2/02-request.png)
1. [Customer reply and internal priority assessment](../evidence/case-09/it-2/03-triage.png)
1. [Kevin’s session resolves and reaches NY-DC-01](../evidence/case-09/it-2/04-ping.png)
1. [TCP connection to port 445 succeeds](../evidence/case-09/it-2/05-port-445.png)
1. [Connectivity findings in Jira](../evidence/case-09/it-2/06-connectivity.png)
1. [JeffTech and Tech map to distinct share roots](../evidence/case-09/it-2/07-paths.webp)
1. [Parent share permissions](../evidence/case-09/it-2/08-parent.webp)
1. [Tech share permissions](../evidence/case-09/it-2/09-share.webp)
1. [Advanced NTFS entries and inheritance](../evidence/case-09/it-2/10-acl.png)
1. [Tech has NTFS Full Control before remediation](../evidence/case-09/it-2/11-full.png)
1. [Kevin belongs only to Domain Users](../evidence/case-09/it-2/12-before.png)
1. [Missing membership documented in Jira](../evidence/case-09/it-2/13-findings.png)
1. [Simulated departmental authorization](../evidence/case-09/it-2/14-approval.png)
1. [Tech membership restored](../evidence/case-09/it-2/16-after.png)
1. [Disposable file created and edited](../evidence/case-09/it-2/17-test.png)
1. [Windows prompts to delete the test file](../evidence/case-09/it-2/18-delete.png)
1. [Internal note records the file tests](../evidence/case-09/it-2/19-validation.png)
1. [Customer asked to verify access](../evidence/case-09/it-2/20-retest.png)
1. [Simulated confirmation from Kevin](../evidence/case-09/it-2/21-confirmation.png)
1. [Closing message prepared for Kevin](../evidence/case-09/it-2/22-reply.png)
1. [IT-2 resolved as Fixed](../evidence/case-09/it-2/23-fixed.png)

</details>

## IT-3 Employee onboarding

The simulated HR request called for a standard account for Daniel Martinez, an IT Support Specialist starting December 28, 2026. I created `dmart@jrosa.com`, required a password change at first sign-in and recorded the job title and department. The request required no administrative rights.

| Assigned through | Purpose | What I verified |
|---|---|---|
| Employees organizational unit | Apply the existing User Desktop Restrictions policy | `gpresult /r` listed the policy under Daniel’s user settings |
| Tech security group | Grant departmental file access | Daniel opened `\\NY-DC-01\Tech` in File Explorer |

The desktop displayed the penguin image from NETLOGON using **Center**. Windows blocked Control Panel, and the **Shut down or sign out** submenu showed only **Sign out**. I checked the visible menu commands. Daniel’s folder test covered opening the share, while Kevin’s test covered file changes.

I replied to HR with the provisioning result and selected **Done** because the requested setup was complete.

![Daniel’s policy results and group membership](../evidence/case-09/it-3/07-result.png)

<details>
<summary>Review the remaining 14 screenshots for IT-3</summary>

1. [Simulated HR request for a December 28 start](../evidence/case-09/it-3/01-request.png)
1. [Acknowledgment to HR](../evidence/case-09/it-3/02-acknowledgement.png)
1. [Internal provisioning checklist](../evidence/case-09/it-3/03-assessment.png)
1. [Account creation in Employees with password change required](../evidence/case-09/it-3/04-account.png)
1. [Job title and department populated](../evidence/case-09/it-3/05-profile.png)
1. [Daniel belongs to Tech and Domain Users](../evidence/case-09/it-3/06-membership.png)
1. [Policy settings including Center wallpaper style](../evidence/case-09/it-3/08-policy-settings.png)
1. [Penguin desktop on Windows 11](../evidence/case-09/it-3/09-wallpaper.png)
1. [Control Panel restriction message](../evidence/case-09/it-3/10-restricted.png)
1. [Only Sign out appears in the tested submenu](../evidence/case-09/it-3/11-menu.png)
1. [Daniel opens the Tech share](../evidence/case-09/it-3/12-share.png)
1. [Provisioning and validation recorded](../evidence/case-09/it-3/13-validation.png)
1. [Completion message to HR](../evidence/case-09/it-3/14-reply.png)
1. [IT-3 resolved as Done](../evidence/case-09/it-3/15-done.png)

</details>

[Back to the lab overview](../README.md)
