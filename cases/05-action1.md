[Home](../README.md) · [Previous case](04-offboarding.md)

# 05 · Assess patch status and export an endpoint inventory

I installed the Action1 agent on the Windows Server 2022 domain controller. I verified the [local process in Task Manager](../evidence/process.png) and matched the hostname to the connected endpoint in Action1.

![Action1 Managed Endpoints report showing one connected server and export options](../evidence/inventory.png)

## Endpoint review

The console reported no missing updates, no vulnerable software and no required reboot for NY-DC-01 at the time of review. My scope was one enrolled server. The results do not establish the status of the Windows 11 client.

## Patch automation

I reviewed the [approval and restart options](../evidence/approval.png) and selected [Run once and Run now](../evidence/schedule.png) for the lab. The selected settings allowed matching non-declined updates without a release delay and allowed a restart if needed, with a one-hour warning.

![Running job waiting for the endpoint](../evidence/job.png)

**Open verification:** The job was waiting for the endpoint. The console's up-to-date status alone cannot show that this run installed a patch. I would check the final job details and record the update identifier, failure reason or no-applicable-updates result.

## Asset management

I reviewed the endpoint name, operating system, connection status, last contact and group. I exported Managed Endpoints as HTML and verified the file in my Audits folder.

![Managed Endpoints HTML report saved in the Audits folder](../evidence/export.png)
