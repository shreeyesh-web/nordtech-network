# IP addressing and cabling plan

## VLANs

| VLAN | Name | Site | Subnet | Gateway | DHCP range |
| --- | --- | --- | --- | --- | --- |
| 10 | ADMIN | Berlin HQ | 192.168.10.0/24 | 192.168.10.1 | .21 to .254 |
| 20 | SALES | Berlin HQ | 192.168.20.0/24 | 192.168.20.1 | .21 to .254 |
| 30 | SERVERS | Berlin HQ | 192.168.30.0/24 | 192.168.30.1 | static only |
| 99 | MANAGEMENT | Berlin HQ | 192.168.99.0/24 | 192.168.99.1 | static only |
| 40 | BRANCH-USERS | Hamburg | 192.168.40.0/24 | 192.168.40.1 | .21 to .254 |
| 98 | MANAGEMENT-BR | Hamburg | 192.168.98.0/24 | 192.168.98.1 | static only |
| 999 | NATIVE-UNUSED | both | none | none | none |

Addresses .1 to .20 in the user VLANs are kept free for gateways, printers and other static devices.

## Point-to-point links

| Link | Subnet | Addresses |
| --- | --- | --- |
| HQ-R1 to BR-R1 (WAN) | 10.0.0.0/30 | HQ-R1 10.0.0.1, BR-R1 10.0.0.2 |
| HQ-R1 to ISP-R (internet) | 203.0.113.0/30 | ISP-R 203.0.113.1, HQ-R1 203.0.113.2 |
| ISP-R to internet server | 198.51.100.0/24 | ISP-R 198.51.100.1, server 198.51.100.10 |

203.0.113.0/24 and 198.51.100.0/24 are documentation ranges (RFC 5737). They stand in for public addresses.

## Static addresses

| Device | Interface | IP address | Gateway | DNS |
| --- | --- | --- | --- | --- |
| HQ-R1 | Gi0/0.10 | 192.168.10.1/24 | none | none |
| HQ-R1 | Gi0/0.20 | 192.168.20.1/24 | none | none |
| HQ-R1 | Gi0/0.30 | 192.168.30.1/24 | none | none |
| HQ-R1 | Gi0/0.99 | 192.168.99.1/24 | none | none |
| HQ-R1 | Gi0/1 | 10.0.0.1/30 | none | none |
| HQ-R1 | Gi0/2 | 203.0.113.2/30 | 203.0.113.1 | none |
| BR-R1 | Gi0/0.40 | 192.168.40.1/24 | none | none |
| BR-R1 | Gi0/0.98 | 192.168.98.1/24 | none | none |
| BR-R1 | Gi0/1 | 10.0.0.2/30 | via OSPF | none |
| ISP-R | Gi0/0 | 203.0.113.1/30 | none | none |
| ISP-R | Gi0/1 | 198.51.100.1/24 | none | none |
| HQ-SW1 | Vlan99 | 192.168.99.11/24 | 192.168.99.1 | none |
| HQ-SW2 | Vlan99 | 192.168.99.12/24 | 192.168.99.1 | none |
| BR-SW1 | Vlan98 | 192.168.98.11/24 | 192.168.98.1 | none |
| DNS-SRV | Fa0 | 192.168.30.10/24 | 192.168.30.1 | 192.168.30.10 |
| WEB-SRV | Fa0 | 192.168.30.11/24 | 192.168.30.1 | 192.168.30.10 |
| INET-SRV | Fa0 | 198.51.100.10/24 | 198.51.100.1 | none |

## DNS records on DNS-SRV

| Name | Type | Address |
| --- | --- | --- |
| web.nordtech.local | A | 192.168.30.11 |
| www.internet.test | A | 198.51.100.10 |

## Switch ports

| Switch | Ports | Use | VLAN |
| --- | --- | --- | --- |
| HQ-SW1 | Fa0/1 to Fa0/10 | Admin PCs | 10 |
| HQ-SW1 | Fa0/11 to Fa0/20 | Sales PCs | 20 |
| HQ-SW1 | Fa0/21 to Fa0/24 | Unused, shut down | 999 |
| HQ-SW1 | Gi0/1 | Trunk to HQ-R1 | 10, 20, 30, 99 |
| HQ-SW1 | Gi0/2 | Trunk to HQ-SW2 | 10, 20, 30, 99 |
| HQ-SW2 | Fa0/1 to Fa0/6 | Servers | 30 |
| HQ-SW2 | Fa0/7 to Fa0/24, Gi0/2 | Unused, shut down | 999 |
| HQ-SW2 | Gi0/1 | Trunk to HQ-SW1 | 10, 20, 30, 99 |
| BR-SW1 | Fa0/1 to Fa0/12 | Branch PCs | 40 |
| BR-SW1 | Fa0/13 to Fa0/24, Gi0/2 | Unused, shut down | 999 |
| BR-SW1 | Gi0/1 | Trunk to BR-R1 | 40, 98 |

## Cabling

| From | Port | To | Port | Cable |
| --- | --- | --- | --- | --- |
| HQ-R1 | Gi0/0 | HQ-SW1 | Gi0/1 | Copper straight-through |
| HQ-R1 | Gi0/1 | BR-R1 | Gi0/1 | Copper cross-over |
| HQ-R1 | Gi0/2 | ISP-R | Gi0/0 | Copper cross-over |
| HQ-SW1 | Gi0/2 | HQ-SW2 | Gi0/1 | Copper cross-over |
| BR-R1 | Gi0/0 | BR-SW1 | Gi0/1 | Copper straight-through |
| ISP-R | Gi0/1 | INET-SRV | Fa0 | Copper cross-over |
| PCs and servers | Fa0 | Access switch | Fa0/x | Copper straight-through |
