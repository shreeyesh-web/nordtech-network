# Troubleshooting method

Work from the bottom up: cable first, then addresses, then routing and services. Write down each step and its result.

| Step | Check | Commands and actions | German term |
| --- | --- | --- | --- |
| 1 | Physical link | Cable plugged in at both ends, link LED on, try another cable or port | Physische Verbindung |
| 2 | Interface status | `show ip interface brief`: is the port up/up or administratively down? | Schnittstellenstatus |
| 3 | VLAN and trunk | `show vlan brief`, `show interfaces trunk`: right VLAN, VLAN allowed on the trunk? | VLAN und Trunk |
| 4 | IP settings | `ipconfig` on the PC: an address starting with 169.254 means no DHCP lease | IP-Einstellungen |
| 5 | Gateway | `ping` the default gateway | Standardgateway |
| 6 | Routing | `show ip route`, `show ip ospf neighbor` | Routing |
| 7 | Name resolution | Ping works by IP but not by name: check DNS with `nslookup` | Namensauflösung |
| 8 | Filters | `show access-lists`: is an ACL blocking the traffic? | Zugriffslisten |
| 9 | Escalate | Document what was checked, then hand over with the ticket | Eskalieren |

## Typical faults

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| PC gets 169.254.x.x | Wrong access VLAN or missing DHCP pool | Check the port VLAN and `show ip dhcp pool` |
| No traffic over a trunk | VLAN not in the allowed list, native VLAN mismatch | Compare `show interfaces trunk` on both ends |
| Port suddenly stops working | Port security violation | `show port-security interface`, then clear the error |
| No OSPF neighbour | Wrong network statement or area | `show ip protocols`, compare both routers |
| Internet works at HQ but not at the branch | Branch subnet missing from the NAT ACL, or `ip nat inside` missing on the WAN port | `show ip nat translations`, check NAT-INSIDE |
