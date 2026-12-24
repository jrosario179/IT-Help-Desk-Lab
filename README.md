# IT Help Desk Lab | Active Directory & Action1

**Jeffrey Rosario** · [GitHub profile](https://github.com/jrosario179) · [Wazuh SOC lab](https://github.com/jrosario179/Wazuh-SOC-Home-Lab)

I built a Windows domain in Oracle VirtualBox and used it to investigate common help desk requests. On the same Windows 11 workstation, I reproduced three reasons a user could be denied access: restricted hours, an account lockout and a disabled account. Each required a different response.

## Support cases

| Case | What I investigated | Result |
|---|---|---|
| [01 · Connectivity and domain join](cases/01-network.md) | Why could the client reach the server while the reverse ping failed? | Scoped an inbound firewall rule and verified the workstation in Active Directory. |
| [02 · Sign-in troubleshooting](cases/02-sign-in.md) | Which account was Windows checking, and when could it sign in? | Identified a local account selection and verified Marc’s domain session. |
| [03 · Account recovery](cases/03-recovery.md) | Why was Kevin locked out? | Confirmed the lockout in Active Directory, unlocked Kevin and retested sign-in. |
| [04 · Employee offboarding](cases/04-offboarding.md) | Did disabling Marc block access? | Confirmed the disabled account and identified a remaining Remote Desktop group membership. |
| [05 · Endpoint management](cases/05-action1.md) | Was the server reporting to Action1, and did it need updates? | Verified connectivity, reviewed patch and vulnerability status, and exported an HTML inventory. |
| [06 · Shared folder access](cases/06-file-sharing.md) | Could Marc open Tech without browsing JeffTech? | Confirmed the parent share denied access, mapped Tech to Z: and verified folder access after switching to a security group. |

## Lab environment

```mermaid
flowchart LR
  subgraph Lab["VirtualBox · 10.0.2.0/24"]
    PC["Windows 11 Pro<br/>DESKTOP-535P71G<br/>10.0.2.11"]
    DC["Windows Server 2022<br/>NY-DC-01<br/>10.0.2.10"]
    PC -->|"DNS and domain sign-in"| DC
  end
  DC -->|"Endpoint agent"| A["Action1 console"]
```

I installed Active Directory Domain Services on NY-DC-01 and configured the Windows 11 client to use the domain controller for DNS. The lab domain is `jrosa.com`. I enrolled the server in Action1.

## Featured case: two different access decisions

| Kevin · temporary lockout | Marc · simulated departure |
|---|---|
| ![Windows reports a locked account](evidence/lockout.png) | ![Windows reports a disabled account](evidence/disabled.png) |
| I confirmed the lockout in Kevin’s account properties and restored access. | I checked for remaining access assignments while Marc was disabled. I later re-enabled him for the file sharing exercise. |

## Next tests

- [ ] Capture the final Action1 job result, including whether any update was applicable.
- [ ] Verify the effective lockout duration and counter reset interval.
- [ ] Test file creation and editing as Marc and compare access with a user outside Tech.

**Scope:** This is a personal training environment with simulated users. I followed KevTech IT Support’s [lab walkthrough](https://www.youtube.com/watch?v=B3BCErYxBZM) and documented my own configuration, troubleshooting and screenshots. The settings reflect the exercises, not a production baseline.
