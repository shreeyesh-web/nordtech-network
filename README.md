# Nordtech GmbH: Multi-Site Network in Cisco Packet Tracer

**Status: work in progress.** The network design, IP plan and device configurations are drafted. Building the topology in Packet Tracer and testing it is the current step.

Nordtech GmbH is a fictional company with a head office in Berlin, a branch office in Hamburg and a server room at the head office. In this project I plan, build, secure and troubleshoot its network the way a small company network is run in practice.

Deutsche Version: [README.de.md](README.de.md)

## Topology

```mermaid
flowchart LR
    ISP["ISP-R<br/>simulated internet"] ---|"203.0.113.0/30"| HQR["HQ-R1<br/>Berlin head office"]
    HQR ---|"WAN 10.0.0.0/30, OSPF area 0"| BRR["BR-R1<br/>Hamburg branch"]
    HQR ---|"802.1Q trunk"| HQSW1["HQ-SW1<br/>office switch"]
    HQSW1 ---|"802.1Q trunk"| HQSW2["HQ-SW2<br/>server room switch"]
    BRR ---|"802.1Q trunk"| BRSW1["BR-SW1<br/>branch switch"]
    HQSW1 --- ADM["Admin PCs<br/>VLAN 10"]
    HQSW1 --- SAL["Sales PCs<br/>VLAN 20"]
    HQSW2 --- SRV["DNS and web server<br/>VLAN 30"]
    BRSW1 --- BRPC["Branch PCs<br/>VLAN 40"]
    ISP --- INET["Internet server<br/>198.51.100.10"]
```

## Features

| Area | What is configured |
| --- | --- |
| Switching | VLANs 10, 20, 30, 40, 98 and 99; 802.1Q trunks with an unused native VLAN 999 |
| Routing | Router-on-a-stick at both sites, OSPF area 0 between the sites, default route shared from HQ |
| Services | DHCP on the routers for user VLANs, DNS and web server in the server VLAN |
| Internet | NAT overload (PAT) on HQ-R1 for both sites |
| Security | ACL blocks the sales VLAN from management networks, SSH only from the admin VLAN, port security and BPDU guard on access ports, unused ports shut down |
| Spanning tree | Rapid PVST+, HQ-SW1 and BR-SW1 as root bridges |

## Progress

- [x] Site requirements and VLAN plan
- [x] IP addressing and cabling plan ([docs/ip-plan.md](docs/ip-plan.md))
- [x] Topology diagram
- [x] Device configurations drafted ([configs/](configs/)), not yet tested
- [x] Verification and troubleshooting checklists ([docs/](docs/))
- [ ] Build the topology in Cisco Packet Tracer and add the .pkt file
- [ ] Apply the configurations and verify connectivity, OSPF, DHCP and NAT
- [ ] Security tests: ACL, port security and SSH access
- [ ] 8 incident reports with Wireshark captures ([incidents/](incidents/))

## Repository structure

```
nordtech-network/
├── README.md
├── README.de.md
├── configs/      one Cisco IOS configuration file per device
├── docs/         IP plan, verification commands, troubleshooting method
└── incidents/    incident report template and planned scenarios
```

## How to use the configurations

1. In Packet Tracer, place 3 Cisco 2911 routers, 3 Cisco 2960 switches, PCs and servers.
2. Connect them as listed in the cabling table in [docs/ip-plan.md](docs/ip-plan.md).
3. On each router and switch, open the CLI, enter `enable` and `configure terminal`, and paste the matching file from [configs/](configs/).
4. Generate the SSH keys with `crypto key generate rsa` (1024 bits), then enter `ip ssh version 2`.
5. Replace every `CHANGE_ME` password.
6. Check the result with the commands in [docs/verification.md](docs/verification.md).

## Tools

Cisco Packet Tracer, Cisco IOS CLI, Wireshark
