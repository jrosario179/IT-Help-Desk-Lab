[Back to the lab](../README.md)

# 06 · Shared folder access

Could Marc open the Tech department folder without browsing the rest of JeffTech? I re-enabled his lab account after the offboarding exercise and tested both network paths from Windows 11.

## Two shares on the same server

I created the JeffTech SMB share on NY-DC-01. I initially gave Marc Modify permission on `C:\Shares\JeffTech`, which covered more than he needed. I removed his direct access to JeffTech and shared `C:\Shares\JeffTech\Tech` separately, selecting Read/Write for Marc in the sharing wizard.

| Path tested as Marc | What Windows showed |
|---|---|
| `\\NY-DC-01\JeffTech` | [Permission denied](../evidence/jefftech-denied.png) |
| `\\NY-DC-01\Tech` | [The empty department folder opened](../evidence/tech-open.png) |

I mapped Tech to drive Z: and ran `net use` in Marc’s session. The output confirmed the drive mapping. The permission error in File Explorer established why Marc could not open JeffTech. The disconnected status alone would not tell me why.

![Command output showing Z: mapped to the Tech share with status OK](../evidence/tech-mapping.png)

## Managing access through Active Directory

I created a [global security group named Tech](../evidence/tech-group.png) and [added Marc](../evidence/tech-member.png). I [removed his individual entry](../evidence/tech-removed.png) from the Tech folder so I could manage access through group membership.

The [sharing wizard](../evidence/tech-sharing.png) showed Read/Write for Tech. The [NTFS permission entry](../evidence/tech-ntfs.png) showed Full Control for `JROSA\Tech` on the folder, subfolders and files. That includes permission to change permissions and take ownership. For a team that edits files, I would test whether Modify meets its needs.

**Retest.** Marc could still open Tech after I switched to the group. I verified folder access only. I did not test creating or editing files.

![Tech opens in File Explorer after the group change](../evidence/tech-retest.png)

## Next test

Create and edit a disposable file as Marc, then repeat the access test with a user outside Tech. Record the results for both accounts.
