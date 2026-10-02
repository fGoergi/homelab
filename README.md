# Homelab-Projekt

Dokumentation zum Aufbau eines eigenen Heimservers auf Basis von Proxmox VE.
Ziel des Projekts ist es, praktische Erfahrung mit Virtualisierung, Linux,
Netzwerktechnik und Betrieb zu sammeln und gleichzeitig Dienste zu betreiben,
die im Alltag tatsächlich genutzt werden.

## Geplante Dienste

| Dienst | Zweck | Umsetzung |
|---|---|---|
| AdGuard Home | netzwerkweiter Werbe- und Trackerfilter | LXC-Container |
| Jellyfin | Medienstreaming im Heimnetz | LXC-Container, Hardware-Transkodierung über Intel Quick Sync |
| Gameserver | Minecraft, Project Zomboid, Valheim für bis zu 4 Spieler | VM mit Panel, jeweils ein Server aktiv |
| Fernzugriff | Administration von außerhalb | WireGuard über die Fritzbox, DynDNS über DuckDNS |
| Backups | Sicherung von VMs, Containern und Spielständen | Proxmox Backup, externe Festplatte |

## Hardware

Lenovo ThinkStation P330 Gen2 (Tower), Intel Core i7-9700K, 32 GB DDR4-2666
(vorübergehend 16 GB, ein Modul im Austausch), 512 GB NVMe-SSD,
Intel UHD Graphics 630.
Details und Begründung der Auswahl: [docs/02-hardwareauswahl.md](docs/02-hardwareauswahl.md)

## Aufbau der Dokumentation

| Kapitel | Inhalt |
|---|---|
| [01 – Zielsetzung und Anforderungen](docs/01-zielsetzung.md) | Was der Server können soll und warum |
| [02 – Hardwareauswahl](docs/02-hardwareauswahl.md) | Entscheidungsprozess, verworfene Alternativen, Kauf |
| [03 – Eingangstest und Speicherdefekt](docs/03-eingangstest.md) | Prüfung der Gebrauchthardware, Fehlersuche, Reklamation |
| [04 – Proxmox-Installation](docs/04-proxmox-installation.md) | Installationsmedium, Grundkonfiguration, Paketquellen |
| [05 – Netzwerkkonzept](docs/05-netzwerk.md) | Adressvergabe, Erreichbarkeit von außen, offene Punkte |
| [06 – AdGuard Home](docs/06-adguard-home.md) | Erster Dienst: netzwerkweiter DNS-Filter im LXC-Container |
| [07 – Fernzugriff](docs/07-fernzugriff.md) | WireGuard über die Fritzbox, DS-Lite-Prüfung, DynDNS mit DuckDNS |
| [08 – Snapshots und Backups](docs/08-backups.md) | Snapshot-Test, täglicher Backup-Job, Autostart nach Stromausfall |
| [09 – Gameserver](docs/09-gameserver.md) | Debian-VM mit Docker, Pelican Panel, Wings und Valheim-Server |
| [10 – Störungsbericht Netzwerkausfall](docs/10-stoerung-netzwerkausfall.md) | Systematische Fehlersuche bei einem Verbindungsverlust des Hosts |

## Status

| Bereich | Stand |
|---|---|
| Hardware beschafft | erledigt |
| Eingangstest | erledigt, ein RAM-Modul defekt, Austausch läuft |
| Proxmox installiert | erledigt (Version 9.2.2) |
| AdGuard Home | installiert, im Testbetrieb auf einem Client |
| Fernzugriff (WireGuard, DynDNS) | erledigt |
| Gameserver | erledigt, Valheim läuft; Test von außen, Minecraft und Project Zomboid offen |
| Backups | vorläufig, täglicher Job auf derselben SSD, externes Laufwerk fehlt |
| Jellyfin | offen |

Letzte Aktualisierung: 01.10.2026
