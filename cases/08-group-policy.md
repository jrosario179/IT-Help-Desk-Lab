[Back to the lab](../README.md)

# 08 · How the Employees OU changed one Windows desktop

On December 24, 2026, I tested two domain accounts on the same Windows 11 workstation. Both received policy information from `NY-DC-01.jrosa.com`. Only Marc received the User Desktop Restrictions policy.

| Account | Active Directory location | Control Panel | Shut down and Restart | Wallpaper |
|---|---|---|---|---|
| Marc | Employees organizational unit | Blocked | Absent from Start power menu | Penguin |
| Kevin | Users container | Opened | Available | Original coastal image |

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

## Compare power options

In the same GPO, I opened **User Configuration → Policies → Administrative Templates → Start Menu and Taskbar**. I enabled **Remove and prevent access to the Shut Down, Restart, Sleep, and Hibernate commands**.

![Enabled policy for power commands](../evidence/gpo08-commands.png)

Marc’s Start power menu showed only **Lock**.

![Marc’s Start power menu showing Lock](../evidence/gpo08-power-marc.png)

In Kevin’s session, the **Shut down or sign out** submenu still offered **Sign out**, **Shut down**, and **Restart**.

![Kevin’s available shutdown and restart commands](../evidence/gpo08-power-kevin.png)

I checked the commands visible in those menus. Other ways of shutting down Windows were outside the test.

## Deploy the wallpaper from NETLOGON

I first checked that Marc could reach the wallpaper on the server. This let me verify file access separately from Group Policy.

![File Explorer lists example-wallpaper.jpg in the NETLOGON Wallpapers folder](../evidence/gpo08-share.png)

I opened **User Configuration → Policies → Administrative Templates → Desktop → Desktop** and enabled **Desktop Wallpaper**. I entered `\\NY-DC-01\NETLOGON\Wallpapers\example-wallpaper.jpg` and used **Center** for the final deployment. The setup screenshot below shows an earlier **Fill** selection. The [policy report from Case 09](../evidence/case-09/it-3/08-policy-settings.png) confirms the final style.

| Enable the policy | Set the image and style |
|---|---|
| ![Enabled policy before entering the path](../evidence/gpo08-enable.png) | ![Wallpaper path entered and Fill selected](../evidence/gpo08-fill.png) |

After refreshing policy and signing back in, I compared the desktops on the same workstation.

| Marc · Employees OU | Kevin · Users container |
|---|---|
| ![Marc’s desktop displaying the penguin wallpaper](../evidence/gpo08-desktop-marc.png) | ![Kevin’s original coastal wallpaper](../evidence/gpo08-desktop-kevin.png) |

## What the test established

Marc received the desktop changes while Kevin retained his previous settings. Comparing the user policy reports with the visible results helped me distinguish a user restriction from a workstation-wide problem. I did not separately test Windows Settings or changes requiring administrator rights.
