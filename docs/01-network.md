# Layer 1: Network

## Objective
Separate the simulated company's staff computers from its servers, so a
compromised staff machine cannot freely reach critical systems.

## Design

![Network diagram]

| Interface | VirtualBox network | Address | Purpose |
|---|---|---|---|
| WAN (em0) | NAT | 10.0.2.15/24 (DHCP) | Internet access |
| LAN (em1) | Internal: staff-lan | 10.10.10.1/24 | Staff computers |
| OPT1 (em2) | Internal: server-lan | 10.10.20.1/24 | Servers |

- DHCP: staff 10.10.10.100–200, servers 10.10.20.100–200
- Firewall: pfSense CE 2.7.2, hostname `fw01.lab.local`
- Staff machine: Windows 11 Enterprise (evaluation), received 10.10.10.100 by DHCP
- Lab networks are VirtualBox internal networks, isolated from my home network

## Firewall policy

| From | To | Decision | Reason |
|---|---|---|---|
| Staff | Servers | Block (logged) | Default deny; specific services will be allowed as servers are added |
| Staff | Internet | Allow | Staff need to work |
| Servers | Staff | Block (logged) | Servers should not start connections to staff machines |
| Servers | Internet | Allow | Updates |

## Rules implemented
Rules are processed top to bottom; the first match applies.

**LAN (staff)**
1. Anti-lockout rule (pfSense default, keeps admin access)
2. Block — LAN subnets → OPT1 subnets — logged
3. Allow — LAN subnets → any (pfSense default)

**OPT1 (servers)**
1. Block — OPT1 subnets → LAN subnets — logged
2. Allow — OPT1 subnets → any

<img width="837" height="287" alt="Screenshot 2026-12-09 135703" src="https://github.com/user-attachments/assets/51a2a754-38b2-4e5d-87c5-140981fee2c8" />

<img width="810" height="178" alt="image" src="https://github.com/user-attachments/assets/0f5ca8b5-029b-48a3-818c-323a33f9418a" />


## Testing

| Test | Before rules | After rules |
|---|---|---|
| Staff pings server gateway (`ping 10.10.20.1`) | Reply | Timed out (blocked) |
| Staff browses the internet | Works | Works |
| Firewall log shows the block | n/a | Yes: 10.10.10.100 → 10.10.20.1, ICMP, rule "Block staff to servers" |

<img width="702" height="187" alt="image" src="https://github.com/user-attachments/assets/0df28575-f7c6-4b07-8c5d-8a0421b9760a" />

<img width="980" height="588" alt="image" src="https://github.com/user-attachments/assets/7d7f603f-b4fa-40f1-bb90-6c8105b24f12" />


The firewall log also showed WAN entries matching the default deny rule
(TCP SA/RA from external port 443). These are late replies to connections
the stateful firewall had already closed this is normal background noise, not an attack.

## Security settings applied
- Changed the default pfSense admin password
- Admin interface reachable only from inside the network, not from WAN
- Logging enabled on block rules, to provide evidence

## Issues and fixes

| Issue | Cause | Fix |
|---|---|---|
| VirtualBox reported "access denied" on the pfSense ISO | The ISO had been extracted a second time, producing a folder instead of a disk image | Extracted only the `.gz` file, once |
| OPT1 missing from the interface list | The third adapter (em2) had not been assigned | Assigned em2 as OPT1 in the console |
| Windows 11 VM showed a black screen and was very slow | Windows' Hyper-V was running underneath VirtualBox (green turtle icon) | Disabled Hyper-V-related features and Memory Integrity, set `hypervisorlaunchtype off`. Trade-off: Memory Integrity is a host protection, to be re-enabled after the project |
| Windows got a 169.254.x.x address | No DHCP reply: [pfSense VM was paused / network name mismatch — write which] | [Started pfSense and renewed the address / corrected the network name] |
| DNS queries refused (`Query refused`) | After changing the LAN address, the DNS resolver still trusted only the old default network | [Restarted the DNS Resolver / set interfaces to All / added an access list — write which fixed it] |
| Firewall logs in UTC, not Dubai time | Time zone setting | Set the time zone to Asia/Dubai, so logs line up across machines |

## What this layer demonstrates
- Network segmentation and default-deny rule design
- Stateful firewall behaviour and rule ordering
- Verifying controls with tests and log evidence
- Layer-by-layer troubleshooting (connectivity → routing → DNS)

## Next
Identity layer: Windows Server domain controller on the server network,
with firewall rules opened only for the services it needs.

<img width="728" height="392" alt="image" src="https://github.com/user-attachments/assets/d4ebb53a-9bf7-4752-bb78-d199319c087a" />
