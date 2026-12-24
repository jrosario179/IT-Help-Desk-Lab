[Home](../README.md) · [Next case](02-sign-in.md)

# 01 · Restore connectivity and join Windows 11 to the domain

I needed the Windows 11 workstation to locate the domain controller and join the domain. I tested IP connectivity separately from domain membership.

| Setting | NY-DC-01 | DESKTOP-535P71G |
|---|---|---|
| IPv4 | 10.0.2.10 | 10.0.2.11 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Gateway | 10.0.2.1 | 10.0.2.1 |
| Preferred DNS | 10.0.2.10 | 10.0.2.10 |

## Investigation

The first client ping to `10.0.2.10` timed out four times. A repeat test returned four replies in 1–3 ms. That capture shows the change in reachability, but it doesn't identify the cause of the first timeout.

![Two client ping tests with four timeouts followed by four replies](../evidence/ping.png)

The server still couldn't ping the client. On the client, I added an inbound Windows Firewall rule for ICMPv4 echo requests from the lab subnet.

```powershell
New-NetFirewallRule -DisplayName "Allow Lab Ping" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow -RemoteAddress 10.0.2.0/24
```

The [PowerShell result](../evidence/firewall.png) shows an enabled rule. The reverse test worked on retest, though I only saved the client-to-server ping output.

## Verification

I selected the domain in System Properties and received the [welcome message](../evidence/join.png). I then matched the client hostname to the computer object in Active Directory Users and Computers.

![DESKTOP-535P71G listed in the Computers container](../evidence/computer.png)
