# Nordtech GmbH: Standortübergreifendes Netzwerk in Cisco Packet Tracer

**Status: in Arbeit.** Netzwerkdesign, IP-Plan und Gerätekonfigurationen sind entworfen. Der aktuelle Schritt ist der Aufbau und Test der Topologie in Packet Tracer.

Die Nordtech GmbH ist eine fiktive Firma mit Hauptsitz in Berlin, einer Filiale in Hamburg und einem Serverraum am Hauptsitz. In diesem Projekt plane, baue, sichere und prüfe ich ihr Netzwerk so, wie ein kleines Firmennetz in der Praxis betrieben wird.

English version: [README.md](README.md)

## Topologie

```mermaid
flowchart LR
    ISP["ISP-R<br/>simuliertes Internet"] ---|"203.0.113.0/30"| HQR["HQ-R1<br/>Hauptsitz Berlin"]
    HQR ---|"WAN 10.0.0.0/30, OSPF Area 0"| BRR["BR-R1<br/>Filiale Hamburg"]
    HQR ---|"802.1Q-Trunk"| HQSW1["HQ-SW1<br/>Büro-Switch"]
    HQSW1 ---|"802.1Q-Trunk"| HQSW2["HQ-SW2<br/>Serverraum-Switch"]
    BRR ---|"802.1Q-Trunk"| BRSW1["BR-SW1<br/>Filial-Switch"]
    HQSW1 --- ADM["Verwaltungs-PCs<br/>VLAN 10"]
    HQSW1 --- SAL["Vertriebs-PCs<br/>VLAN 20"]
    HQSW2 --- SRV["DNS- und Webserver<br/>VLAN 30"]
    BRSW1 --- BRPC["Filial-PCs<br/>VLAN 40"]
    ISP --- INET["Internet-Server<br/>198.51.100.10"]
```

## Funktionen

| Bereich | Konfiguration |
| --- | --- |
| Switching | VLANs 10, 20, 30, 40, 98 und 99; 802.1Q-Trunks mit ungenutztem Native VLAN 999 |
| Routing | Router-on-a-Stick an beiden Standorten, OSPF Area 0 zwischen den Standorten, Default-Route vom Hauptsitz verteilt |
| Dienste | DHCP auf den Routern für die Benutzer-VLANs, DNS- und Webserver im Server-VLAN |
| Internet | NAT Overload (PAT) auf HQ-R1 für beide Standorte |
| Sicherheit | ACL sperrt das Vertriebs-VLAN für Management-Netze, SSH nur aus dem Verwaltungs-VLAN, Port Security und BPDU Guard auf Access-Ports, ungenutzte Ports abgeschaltet |
| Spanning Tree | Rapid PVST+, HQ-SW1 und BR-SW1 als Root Bridge |

## Fortschritt

- [x] Anforderungen der Standorte und VLAN-Plan
- [x] IP-Adress- und Verkabelungsplan ([docs/ip-plan.md](docs/ip-plan.md))
- [x] Topologie-Diagramm
- [x] Gerätekonfigurationen entworfen ([configs/](configs/)), noch nicht getestet
- [x] Checklisten für Prüfung und Fehlersuche ([docs/](docs/))
- [ ] Topologie in Cisco Packet Tracer aufbauen und .pkt-Datei hinzufügen
- [ ] Konfigurationen einspielen und Verbindungen, OSPF, DHCP und NAT prüfen
- [ ] Sicherheitstests: ACL, Port Security und SSH-Zugang
- [ ] 8 Störungsberichte mit Wireshark-Mitschnitten ([incidents/](incidents/))

## Aufbau des Repositorys

```
nordtech-network/
├── README.md
├── README.de.md
├── configs/      eine Cisco-IOS-Konfiguration pro Gerät
├── docs/         IP-Plan, Prüfbefehle, Vorgehen bei der Fehlersuche
└── incidents/    Vorlage für Störungsberichte und geplante Szenarien
```

## Konfigurationen verwenden

1. In Packet Tracer 3 Router Cisco 2911, 3 Switches Cisco 2960, PCs und Server platzieren.
2. Die Geräte nach der Verkabelungstabelle in [docs/ip-plan.md](docs/ip-plan.md) verbinden.
3. Auf jedem Router und Switch die CLI öffnen, `enable` und `configure terminal` eingeben und die passende Datei aus [configs/](configs/) einfügen.
4. Die SSH-Schlüssel mit `crypto key generate rsa` (1024 Bit) erzeugen, danach `ip ssh version 2` eingeben.
5. Jedes Passwort `CHANGE_ME` ersetzen.
6. Das Ergebnis mit den Befehlen in [docs/verification.md](docs/verification.md) prüfen.

## Werkzeuge

Cisco Packet Tracer, Cisco IOS CLI, Wireshark
