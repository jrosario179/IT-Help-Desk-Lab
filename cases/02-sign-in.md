[Home](../README.md) · [Next case](03-recovery.md)

# 02 · Identify the account and check sign-in hours

Kevin's sign-in failed on a domain-joined workstation. I checked the “Sign in to” line before considering a password reset.

| Sign-in | What I found |
|---|---|
| `DESKTOP-535P71G\kevin` | The [sign-in screen](../evidence/local.png) targeted the workstation. Kevin was absent from its local account list. |
| `.\Jeff` | I used the existing local account to regain access. |
| `JROSA\Kevin` | This identifies Kevin in the domain. I later verified the user in [Active Directory](../evidence/unlock.png). |

## Separate test with Marc

I created Marc in Active Directory and ran `net user marc /domain`. The [account query](../evidence/hours.png) showed an active account with all workstations allowed, but permitted hours ran only from midnight to noon each day.

Windows displayed a time restriction during testing. I also verified a successful session by opening the account menu and checking the domain suffix. The denial screen does not show the username or time, so the captures cannot establish exactly when the schedule changed.

| Time restriction | Confirmed domain session |
|---|---|
| ![Windows sign-in time restriction](../evidence/restricted.png) | ![Marc signed in with a jrosa.com account](../evidence/session.png) |

**Support decision:** Check the account source and the exact Windows error first. Changing a password would leave a sign-in schedule restriction in place.
