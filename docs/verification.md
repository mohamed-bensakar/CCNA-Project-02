# Verification Guide

These are the results expected from the current configuration. Run each test in Packet Tracer to confirm it. The first ping may time out while ARP resolves.

PC addresses come from DHCP, so run `ipconfig` on the destination PC first.

## Connectivity Tests

| # | From | Test | Expected | Proves |
|:-:|---|---|---|---|
| 1 | PC6 (Branch) | `ipconfig` | 172.16.1.11 or higher | DHCP relay |
| 2 | PC4 (IT) | ping 10.10.10.1 | Success | VLAN gateway |
| 3 | PC0 (Sales) | ping a Finance PC (PC2) | Success | Inter-VLAN routing |
| 4 | PC4 (IT) | ping a Branch PC (PC6) | Success | OSPF over the WAN |
| 5 | PC0 (Sales) | ping an IT PC (PC4) | **Blocked** | ACL 110 |
| 6 | PC4 (IT) | ping a Sales PC (PC0) | **Fails** | [Known issue](improvements.md) |
| 7 | PC0 (Sales) | open `http://www.novatech.local` in the web browser | Page loads | DNS and web server |
| 8 | PC4 (IT) | `ssh -l admin 10.10.10.1` | Password prompt | SSH access |

## Show Commands

| Feature | Device | Command | Look for |
|---|---|---|---|
| OSPF neighbor | R-HQ | `show ip ospf neighbor` | 2.2.2.2 in FULL state |
| Routes | R-Branch | `show ip route` | `O` routes to the 10.10.x.0 networks |
| DHCP leases | R-HQ | `show ip dhcp binding` | Leases from all four pools |
| ACL hits | R-HQ | `show access-lists` | Matches on the `deny` line |
| Trunks | SW-CORE | `show interfaces trunk` | VLANs 10, 20, 30 allowed |
| Port security | SW-IT | `show port-security interface fa1/1` | Enabled, violation mode Restrict |
| SSH | R-HQ | `show ip ssh` | SSH enabled |
