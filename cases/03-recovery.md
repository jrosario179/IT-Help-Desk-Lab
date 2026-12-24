[Home](../README.md) · [Next case](04-offboarding.md)

# 03 · Restore access for a locked domain user

**Ticket:** Kevin could no longer sign in after the lab's failed sign-in test. Windows reported an [account lockout](../evidence/lockout.png).

## Policy under test

I configured a [three-attempt threshold](../evidence/threshold.png) in Default Domain Policy and verified that its [domain link was enabled and enforced](../evidence/policy.png). I entered 360 minutes in the duration dialog, but the background policy list still showed 30. The effective duration needs a separate check with `net accounts /domain`.

## Resolution

1. I opened Kevin's properties in Active Directory Users and Computers and confirmed the domain and username.
2. The Account tab reported a lockout on the domain controller. I selected **Unlock account**.
3. I retried sign-in. Windows advanced to Kevin's Welcome screen.

| Directory check | Retest |
|---|---|
| ![Kevin’s properties show an active lockout and the unlock option](../evidence/unlock.png) | ![Kevin’s Welcome screen after the unlock](../evidence/welcome.png) |

**Outcome:** The lockout stopped blocking Kevin. The manual unlock did not test automatic expiry.

## Separate password policy check

I changed the [maximum password age](../evidence/age.png) from 42 to 90 days. Marc’s [earlier query](../evidence/hours.png) and [later query](../evidence/account.png) showed the same December 21 password-set date. The expiration date moved from February 1 to March 21, 2027, consistent with the 90-day setting.
