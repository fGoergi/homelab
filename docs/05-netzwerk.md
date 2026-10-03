# 05 – Netzwerkkonzept

**Kurz gesagt:** Hier lege ich fest, welche Dienste welche feste Adresse bekommen, was von außen
erreichbar sein darf (nur die Spielserver) und wie die Verwaltung aus der Ferne läuft
(per VPN). Einige der hier geplanten Punkte sind inzwischen umgesetzt, siehe
[Kapitel 07](07-fernzugriff.md) und [Kapitel 09](09-gameserver.md).

## Anschluss

Der Server steht an einem **VDSL-Anschluss** (kein Kabel, kein Glasfaser). Für
die Erreichbarkeit der Gameserver von außen sind zwei Eigenschaften relevant:

**Upload-Bandbreite.** Bei VDSL 100 typischerweise rund 40 Mbit/s. Der Bedarf
liegt bei grob einigen hundert Kbit/s bis etwa 1 Mbit/s pro Spieler, bei vier
Spielern also im niedrigen einstelligen Mbit-Bereich. Ausreichend Reserve
vorhanden.

**Öffentliche IPv4-Adresse.** Bei DS-Lite-Anschlüssen (verbreitet bei Kabel und
manchen Glasfaseranbietern) existiert keine eigene öffentliche IPv4-Adresse,
Portweiterleitungen funktionieren dann nicht. Bei klassischem VDSL ist in der
Regel eine echte öffentliche Adresse vorhanden.

**Prüfung:** Die im Router angezeigte IPv4-Adresse mit der auf einem Dienst wie
wieistmeineip.de angezeigten Adresse vergleichen. Stimmen beide überein, liegt
eine echte öffentliche Adresse vor. Beginnt die Router-Adresse mit 100.64 bis
100.127 oder wird DS-Lite explizit genannt, ist kein direktes Port-Forwarding
möglich.

**Ergebnis:** Es liegt eine echte öffentliche IPv4-Adresse vor, kein DS-Lite.
Die Durchführung ist in [Kapitel 07](07-fernzugriff.md) beschrieben.

*Ausweichlösungen für diesen Fall:* playit.gg (Tunneldienst, Freunde tragen eine
bereitgestellte Adresse direkt im Spiel ein) oder Tailscale/ZeroTier (Freunde
treten einem privaten Mesh-Netz bei; aufwendiger in der Einrichtung, dafür
sicherer).

## Adressplan

Heimnetz: `192.168.178.0/24`, Gateway und DNS vorläufig `192.168.178.1`.

Die Adressen der Dienste vergebe ich bewusst **außerhalb des DHCP-Bereichs**
der Fritzbox, damit der Router sie nicht an andere Geräte vergeben kann.
Andernfalls kommt es zu Adresskonflikten, die sich als sporadische
Netzwerkprobleme äußern und schwer zu diagnostizieren sind.

| Adresse | Host | Dienst | Status |
|---|---|---|---|
| 192.168.178.1 | Fritzbox | Router, DHCP, DNS | vorhanden |
| 192.168.178.10 | pve | Proxmox VE, Weboberfläche auf Port 8006 | aktiv |
| 192.168.178.11 | adguard | AdGuard Home (LXC 100) | aktiv |
| 192.168.178.12 | *geplant* | Jellyfin | offen |
| 192.168.178.13 | gameserver | Gameserver-VM (VM 200) | aktiv |

## Geplante Portweiterleitungen

Ich leite ausschließlich weiter, was von außen erreichbar sein muss. Die
Proxmox-Weboberfläche und SSH gebe ich **nicht** ins Internet frei; der
Fernzugriff auf die Administration läuft über VPN (umgesetzt mit WireGuard,
siehe [Kapitel 07](07-fernzugriff.md)).

| Spiel | Port | Protokoll | Status |
|---|---|---|---|
| Minecraft | 25565 | TCP | geplant |
| Valheim | 2456–2458 | UDP | eingerichtet |
| Project Zomboid | 16261, 16262 | UDP | eingerichtet |

## Dynamische IP-Adresse

Bei Privatanschlüssen wechselt die öffentliche IP-Adresse in der Regel
regelmäßig. Damit Mitspieler nicht jedes Mal eine neue Adresse eintragen
müssen, ist ein DynDNS-Dienst vorgesehen (MyFRITZ!, DuckDNS oder deSEC).
Umgesetzt habe ich das mit DuckDNS, siehe [Kapitel 07](07-fernzugriff.md).

## Risiko: DNS als Single Point of Failure

Sobald AdGuard Home als DNS-Server für das gesamte Heimnetz eingetragen ist,
hängt die Internetnutzung aller Geräte am Server. Fällt er aus oder wird er für
Wartungsarbeiten neu gestartet, ist im Haushalt scheinbar „das Internet weg".

Geplante Gegenmaßnahmen:

- im Router einen zweiten DNS-Server hinterlegen
- mittelfristig eine zweite AdGuard-Instanz auf separater Hardware
- Wartungsarbeiten möglichst nicht aus der Ferne durchführen

## Offene Punkte

- [x] DS-Lite-Prüfung durchführen und Ergebnis dokumentieren
- [ ] DHCP-Bereich der Fritzbox dokumentieren
- [x] DynDNS einrichten
- [x] VPN-Zugang einrichten

## Was ich dabei gelernt habe

- Den Adressplan lege ich fest, bevor der erste Dienst installiert wird.
  Nachträglich Adressen umzuziehen ist mühsam, und Konflikte mit dem DHCP-Bereich
  äußern sich als schwer greifbare, sporadische Fehler.
- Die DS-Lite-Frage gehört an den Anfang jeder Planung, denn sie entscheidet, ob
  Portfreigaben und ein eigenes VPN überhaupt möglich sind.
- Jeder Dienst, von dem andere abhängen (hier DNS), wird zum möglichen Single
  Point of Failure. Das muss man vor der Umstellung bedenken, nicht danach.

---

[← 04 – Proxmox-Installation](04-proxmox-installation.md) · [Übersicht](../README.md) · [06 – AdGuard Home →](06-adguard-home.md)
