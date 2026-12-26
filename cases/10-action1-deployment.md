# Case 10 · Deploying updates to two domain endpoints

[Lab overview](../README.md) · [Earlier server inventory](05-action1.md) · [Jira support cases](09-jira-service-management.md)

**Result.** I configured Action1 discovery for `jrosa.com` and ran one update job across the Windows Server 2022 domain controller and Windows 11 workstation. The job completed in 55 minutes. The detailed workstation log confirms successful installations and a reboot.

| Endpoint | Evidence | Conclusion |
|---|---|---|
| `NY-DC-01.jrosa.com` | Deployer running, endpoint connected and selected | The server was in scope. Its individual update outcome remains unverified. |
| `DESKTOP-535P71G.jrosa.com` | Endpoint connected, action completed with Success | Action1 recorded a successful reboot and application installations. |

## Configure discovery

I installed Action1 Deployer on NY-DC-01. The installer reported a successful cloud connection and service startup. I checked the connection in the console and confirmed the domain in the discovery banner.

![Active Directory discovery configured on NY-DC-01 for jrosa.com](../evidence/case-10/03-discovery.png)

<details>
<summary>Installation and connection checks</summary>

![Installer reports cloud connection and service startup](../evidence/case-10/01-install.png)

![Deployer connection to the domain controller succeeds](../evidence/case-10/02-connection.png)

</details>

**Security review.** I used the domain Administrator account in this isolated lab. For production I would use a dedicated service identity with local administrator rights limited to the target endpoints and review which computers discovery can enroll.

## Verify the endpoints and launch the job

I checked the [agent processes on the server](../evidence/case-10/04-process.png) and found the [Windows 11 endpoint in the console](../evidence/case-10/05-workstation.png). Collection was still in progress, so I used this view to confirm connectivity only.

![Both devices are Connected in the Select Endpoints step](../evidence/case-10/06-targets.png)

I selected **Deploy Updates: All** for both devices and monitored [the job at 45%](../evidence/case-10/07-progress.png). I opened the workstation details to see what actually installed.

## Read the deployment log

Times below follow the Action1 console on December 25, 2026.

| Time | Recorded action |
|---|---|
| 7:13 PM | The two-endpoint job started. |
| 7:15 PM | OneDrive 26.218.1108.0006 installed. Action1 took over OneDrive updates. |
| 7:18 PM | Windows Malicious Software Removal Tool KB890830 installed. |
| 7:36 PM | Microsoft Teams installed. Windows update KB5143899 required a reboot to finish. |
| 7:56 PM | The workstation reboot and endpoint action succeeded. |
| 8:08 PM | Action1 marked the overall job Completed. |

![Windows 11 deployment history with individual updates and reboot success](../evidence/case-10/08-client-log.png)

![Completed job with both endpoints and start and end times](../evidence/case-10/09-complete.png)

## What remains to verify

The console distinguishes the job status from the outcome on each device. Before reporting patch compliance, I would review the server’s action log, confirm the installed Windows build after reboot and refresh both inventories. These captures do not establish that every vulnerability was remediated.

[Return to the case index](../README.md#help-desk-support-cases)
