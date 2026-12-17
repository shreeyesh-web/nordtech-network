# Verification checklist

Run these checks after the configurations are applied. The "Expected result" column is what a working network should show. Real results will be recorded once the Packet Tracer build is done.

## Switches

| Command | Device | Expected result |
| --- | --- | --- |
| `show vlan brief` | all switches | Access ports listed in the right VLAN |
| `show interfaces trunk` | all switches | Trunk ports up, native VLAN 999, only the planned VLANs allowed |
| `show spanning-tree vlan 10` | HQ-SW1 | "This bridge is the root" |
| `show port-security interface fa0/1` | HQ-SW1 | Port security enabled, sticky MAC learned |
| `show ip interface brief` | all switches | Management VLAN interface up/up |

## Routers

| Command | Device | Expected result |
| --- | --- | --- |
| `show ip interface brief` | HQ-R1, BR-R1 | All used interfaces and subinterfaces up/up |
| `show ip ospf neighbor` | HQ-R1, BR-R1 | Neighbour 2.2.2.2 or 1.1.1.1 in state FULL |
| `show ip route` | BR-R1 | `O` routes to the HQ VLANs and an `O*E2` default route |
| `show ip dhcp binding` | HQ-R1, BR-R1 | Leases for the user PCs |
| `show ip nat translations` | HQ-R1 | Entries after a PC pings 198.51.100.10 |
| `show access-lists` | HQ-R1 | Matches on SALES-IN after the ACL test |

## End devices

| Test | From | Expected result |
| --- | --- | --- |
| `ipconfig` | any PC | Address from the right DHCP pool, correct gateway and DNS |
| `ping 192.168.30.11` | admin PC | Replies from the web server |
| `ping 192.168.40.21` | admin PC | Replies from a branch PC across the WAN |
| `ping 198.51.100.10` | branch PC | Replies from the internet server through NAT at HQ |
| `nslookup web.nordtech.local` | any PC | Resolves to 192.168.30.11 |
| `ping 192.168.99.11` | sales PC | Fails, because the SALES-IN ACL blocks it |
| `ssh -l admin 192.168.99.11` | admin PC | Login prompt |
| `ssh -l admin 192.168.99.11` | sales PC | Fails |
