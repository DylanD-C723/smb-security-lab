## What I built
A pfSense firewall separating the company into two internal networks.

| Interface | Network | Address | Purpose |
|---|---|---|---|
| WAN (em0) | VirtualBox NAT | 10.0.2.15/24 (DHCP) | Internet access |
| LAN (em1) | staff-lan | 10.10.10.1/24 | Staff computers |
| OPT1 (em2) | server-lan | 10.10.20.1/24 | Servers |

DHCP gives staff machines 10.10.10.100–200 and servers 10.10.20.100–200.

## Why
Separating staff and servers limits how far an attacker can move
if a staff computer is compromised.

## Issues I hit and fixed
- The ISO was extracted twice, producing a folder instead of a disk image.
  VirtualBox reported "access denied." Fixed by extracting only the .gz.
- OPT1 didn't appear until the third interface (em2) was assigned.


<img width="728" height="392" alt="image" src="https://github.com/user-attachments/assets/d4ebb53a-9bf7-4752-bb78-d199319c087a" />
