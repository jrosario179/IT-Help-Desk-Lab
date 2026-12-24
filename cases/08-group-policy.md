[Back to the lab](../README.md)

# 08 · Why could Kevin open Control Panel when Marc couldn't?

On December 24, 2026, I tested two domain accounts on the same Windows 11 workstation. Both received policy information from `NY-DC-01.jrosa.com`. Only Marc received the restriction.

| Account | Active Directory location | Applied user GPOs | Control Panel |
|---|---|---|---|
| Marc | Employees organizational unit | User Desktop Restrictions | Blocked |
| Kevin | Users container | None listed | Opened |

## Configure the restriction

I created a Group Policy Object (GPO) named **User Desktop Restrictions** without a starter template.

![New GPO dialog showing User Desktop Restrictions](../evidence/gpo08-create.png)

In **User Configuration → Policies → Administrative Templates → Control Panel**, I enabled **Prohibit access to Control Panel and PC settings**.

![Group Policy Management Editor with the Control Panel restriction set to Enabled](../evidence/gpo08-setting.png)

## Choose who receives the policy

I created an organizational unit (OU) called **Employees** in `jrosa.com`. I moved Marc into Employees and left Kevin in Users so I could compare their access.

| Creating Employees | Checking Marc’s location |
|---|---|
| ![New Employees OU with accidental deletion protection selected](../evidence/gpo08-ou.png) | ![Active Directory Users and Computers showing Marc in Employees](../evidence/gpo08-member.png) |

I linked the GPO to Employees. In Group Policy Management, I checked that **Link Enabled** was **Yes** and **GPO Status** was **Enabled**. The separate **Enforced** flag was **No**.

![Employees OU showing the enabled policy link](../evidence/gpo08-link.png)

## Test Marc’s session

I ran `gpupdate /force`. Windows reported successful computer and user policy updates.

![Both policy updates completed successfully in Marc’s session](../evidence/gpo08-refresh.png)

The refresh confirmed that Windows processed the update. To see which policy applied, I ran `gpresult /scope user /r`. The report showed `OU=Employees` and listed **User Desktop Restrictions**.

![Marc’s user policy report lists the restriction](../evidence/gpo08-marc.png)

I ran `control` to open Control Panel. Windows blocked the attempt.

![Windows reports that restrictions prevented Marc from opening Control Panel](../evidence/gpo08-blocked.png)

## Compare Kevin’s session

I signed in as Kevin and ran the same user policy query. His report showed `CN=Users` and **N/A** under Applied Group Policy Objects. That result covers user policies only. Both reports listed the local policy as empty.

![Kevin’s report shows the Users container and no applied user GPOs](../evidence/gpo08-kevin.png)

When I ran `control`, Kevin could open Control Panel.

![Control Panel opens in category view for Kevin](../evidence/gpo08-allowed.png)

## What the test established

The two results matched the intended scope. Checking both the policy report and the application showed which account received the GPO and what changed for that user. I tested opening Control Panel only. Windows Settings and changes requiring administrator rights remain untested.
