
# Layer 2: Identity

## Objective
Build the simulated company's central identity system, so users,
computers and permissions are managed in one place, as in a real business.

## Design

| Item | Value |
|---|---|
| Domain | `corp.lab.local` (NetBIOS name: CORP) |
| Domain controller | DC01, Windows Server 2022 Standard (evaluation, Desktop Experience) |
| Address | 10.10.20.10/24 (static), on the server network |
| Gateway | 10.10.20.1 (pfSense) |
| DNS | DC01 itself (127.0.0.1), forwarding unknown names to 1.1.1.1 |

A static address keeps the domain controller at the same address,
so every computer can always find it. It sits outside the DHCP range
(10.10.20.100–200) to avoid conflicts.

## Structure

```
corp.lab.local
└── Corp
    ├── Finance   (group: Finance-Staff)
    ├── HR        (group: HR-Staff)
    ├── IT        (group: IT-Staff)
    └── Sales     (group: Sales-Staff)
```

Organisational units (OUs) group accounts by department, so policies
can be applied per department. Groups grant access to many users at
once instead of one by one.

## Users (fictional)

| Name | Username | Department |
|---|---|---|
| Sara Khan | sara.khan | Finance |
| Omar Haddad | omar.haddad | Finance |
| Lina Saleh | lina.saleh | HR |
| Ravi Menon | ravi.menon | IT |
| Maya Fernandes | maya.fernandes | IT |
| Yousef Nasser | yousef.nasser | Sales |
| Priya Shah | priya.shah | Sales |
| Daniel Brooks | daniel.brooks | Sales |

Created with a PowerShell script (`scripts/create-users.ps1`). The initial
password is entered at run time and is not stored in the script.

<img width="1123" height="802" alt="image" src="https://github.com/user-attachments/assets/1edda62e-17a6-4c3a-ab8d-9736216442ad" />

## Build steps (summary)
1. Installed Windows Server 2022 on the server network
2. Renamed to DC01 and set a static IP address
3. Installed the Active Directory Domain Services role
4. Promoted DC01 to a domain controller in a new forest (`corp.lab.local`)
5. Set DNS to the server itself and added a forwarder for internet names
6. Created OUs, groups and users with PowerShell
7. Set the time zone to Asia/Dubai so logs match across machines

## Security notes
- Administrator and recovery (DSRM) passwords set and stored outside the lab
- Clocks matter: Active Directory logins (Kerberos) fail if machines'
  clocks differ by more than 5 minutes
- Snapshots taken before introducing deliberate weaknesses

## Issues and fixes

| Issue | Cause | Fix |
|---|---|---|
| Windows Server wouldn't install | Downloaded the "Languages and Optional Features" ISO instead of the installer | Downloaded the evaluation ISO (`SERVER_EVAL_x64FRE`) |
| DC01 could get an address but couldn't ping the firewall or reach the internet | [Rule order was wrong at first, and] the OPT1 allow rule was set to TCP only. The firewall log showed DNS (UDP 53) hitting the default deny rule | Fixed the rule order and set the allow rule's protocol to Any |
| Getting a DHCP address didn't prove traffic was allowed | pfSense automatically allows DHCP on interfaces running its DHCP server, regardless of rules | Learned to test with ping and DNS, not just an address |
| PowerShell showed "already exists" errors | The user script was run twice | Confirmed all users existed with `Get-ADUser`; no action needed |
| DC01 showed the wrong time | Time zone defaulted to a US zone | Set to Asia/Dubai |

## What this layer demonstrates
- Building and configuring Active Directory from scratch
- Static addressing and the role of DNS in a Windows domain
- Using PowerShell to automate account creation
- Diagnosing a connectivity fault from firewall logs

<img width="1390" height="811" alt="image" src="https://github.com/user-attachments/assets/05ec9499-75f9-4e76-a01d-583b328ed336" />


## Domain join and firewall
WS01 (Windows 11) joined `corp.lab.local`. Users log in with domain
accounts, authenticated by DC01.

Instead of opening all traffic from staff to servers, the firewall allows
only the ports a domain login needs, and only to DC01:

| Alias | Ports |
|---|---|
| AD_TCP | 53, 88, 135, 389, 445, 464, 636, 3268–3269, 49152–65535 |
| AD_UDP | 53, 88, 123, 389, 464 |

Trade-off: the dynamic RPC range (49152–65535) is wide. Real environments
sometimes restrict it on the domain controller.

Staff machines get DC01 as their only DNS server through pfSense's DHCP,
so they can always find the domain.

<img width="477" height="183" alt="image" src="https://github.com/user-attachments/assets/794025af-2456-4395-be41-cbedd0a6a555" />

<img width="979" height="608" alt="image" src="https://github.com/user-attachments/assets/97fa9f08-713d-4019-8df5-594870749ea6" />


## Additional issues and fixes

| Issue | Cause | Fix |
|---|---|---|
| DNS timed out from staff machines | DC01 was powered off; the firewall log showed traffic allowed, which pointed to the server | Started DC01; start order is now pfSense → DC01 → WS01 |
| Domain join: "Access is denied" | PowerShell wasn't running as administrator | Reran it elevated |
| User accounts created disabled | The initial password failed the domain's complexity rules, so Windows created the accounts without passwords | Reset compliant passwords and enabled the accounts |



