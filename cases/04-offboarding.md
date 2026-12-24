[Home](../README.md) · [Next case](05-action1.md)

# 04 · Disable access after a simulated employee departure

Marc had previously signed in and was listed in [Remote Desktop Users](../evidence/rdp.png). The membership confirms permission was assigned. I did not capture a completed remote session.

## Action and verification

I selected **Disable Account** in Active Directory Users and Computers and kept the user object for review. I tested sign-in again and received a disabled-account message.

![Active Directory confirms that Marc was disabled](../evidence/confirmation.png)

I ran `net user marc /domain` to verify the directory state independently.

![Marc is inactive and remains listed in Remote Desktop Users](../evidence/account.png)

| Finding | Decision |
|---|---|
| Account active = No | Keep the account disabled. The simulated employee had left. |
| Logon hours allowed = All | An hours restriction no longer explained the denial. |
| Remote Desktop Users still listed | Review and remove obsolete membership before any future reactivation. |

**Follow-up:** I reached the workstation's profile deletion prompt. I did not capture a refreshed profile list, so cleanup remains unverified. Deleting a local profile and disabling the domain identity are separate actions.
