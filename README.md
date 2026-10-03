# Homelab – mein eigener Heimserver mit Proxmox

Ich bin 20 Jahre, Student und baue einen Heimserver auf, um Virtualisierung, Linux,
Netzwerktechnik und den Betrieb von Diensten nicht nur aus der Vorlesung zu
kennen, sondern selbst zu verantworten. Der Server läuft rund um die Uhr bei
meinen Eltern; ich verwalte ihn aus meiner eigenen Wohnung per VPN. Darauf
laufen ein netzwerkweiter Werbefilter und Gameserver für meinen Freundeskreis.

Diese Dokumentation hält nicht nur fest, *was* ich gemacht habe, sondern vor
allem *warum*: welche Alternativen ich verworfen habe, welche Probleme
aufgetreten sind und wie ich sie gelöst habe.

![Proxmox-Übersicht des Servers](assets/screenshots/proxmox-uebersicht.png)

## Auf einen Blick

| | |
|---|---|
| **Hardware** | Lenovo ThinkStation P330 (gebraucht, 360 €), Intel i7-9700K, 32 GB RAM, 512 GB NVMe |
| **Hypervisor** | Proxmox VE 9.2 |
| **Dienste** | AdGuard Home (LXC), Gameserver-VM mit Docker und Pelican Panel |
| **Spiele** | Valheim, Project Zomboid, Minecraft in Planung |
| **Fernzugriff** | WireGuard über die Fritzbox, DynDNS über DuckDNS |
| **Sicherung** | Snapshots, täglicher Backup-Job |

## Architektur

```mermaid
flowchart LR
    Spieler["Mitspieler<br/>(Internet)"] -- "nur Spielports, UDP" --> FB
    Admin["Ich, unterwegs<br/>(Laptop, Smartphone)"] -. "WireGuard-VPN" .-> FB
    FB["Fritzbox<br/>Router, DynDNS, VPN"] --> PVE

    subgraph PVE["Proxmox VE · ThinkStation P330"]
        CT100["LXC 100 · adguard<br/>AdGuard Home"]
        subgraph VM200["VM 200 · gameserver (Debian 13)"]
            Panel["Pelican Panel<br/>(Docker)"]
            Wings["Wings"]
            Games["Spielserver-Container<br/>Valheim · Project Zomboid"]
            Panel --> Wings --> Games
        end
    end
```

Aus dem Internet erreichbar sind ausschließlich die Spielports.
Verwaltungsoberflächen (Proxmox, Pelican, SSH) gibt es nur im Heimnetz oder
über den VPN-Tunnel.

## Highlights

- **[Defektes RAM-Modul gefunden, bevor es Ärger machte](docs/03-eingangstest.md):**
  Vier MemTest86-Durchläufe, systematisch eingegrenzt bis auf ein einzelnes
  Modul mit einem reproduzierbaren Bitfehler, anschließend erfolgreich
  reklamiert.
- **[VPN statt offener Verwaltungsoberflächen](docs/07-fernzugriff.md):**
  Warum ich das Gameserver-Panel bewusst nicht ins Internet gestellt habe und
  stattdessen den Zugriff über WireGuard löse.
- **[Ein Docker-Image, das es nicht mehr gab](docs/09-gameserver.md):**
  „denied" hieß nicht „kein Zugriff", sondern „umbenannt". Eine Lektion darüber,
  dass auch offizielle Dokumentation veralten kann.
- **[Störungsbericht: Am Ende war es das Kabel](docs/10-stoerung-netzwerkausfall.md):**
  Fehlersuche von unten nach oben, mit allen Zwischenschritten.

## Technologien und Themen

Proxmox VE · KVM/QEMU · LXC · Debian · Docker und Docker Compose · systemd ·
WireGuard · DNS (AdGuard Home) · DynDNS · Portfreigaben und NAT ·
Backup-Strategie · systematische Fehlersuche · Hardware-Diagnose (MemTest86)

## Kapitel

| Kapitel | Inhalt |
|---|---|
| [01 – Zielsetzung und Anforderungen](docs/01-zielsetzung.md) | Was der Server können soll und warum ein Hypervisor |
| [02 – Hardwareauswahl](docs/02-hardwareauswahl.md) | Entscheidung in einem schwierigen RAM-Markt, verworfene Alternativen |
| [03 – Eingangstest und Speicherdefekt](docs/03-eingangstest.md) | Prüfung der Gebrauchthardware, Fehlersuche, Reklamation |
| [04 – Proxmox-Installation](docs/04-proxmox-installation.md) | Installationsmedium, Grundkonfiguration, Paketquellen |
| [05 – Netzwerkkonzept](docs/05-netzwerk.md) | Adressplan, Erreichbarkeit von außen, Risiken |
| [06 – AdGuard Home](docs/06-adguard-home.md) | Netzwerkweiter DNS-Filter im LXC-Container, schrittweise Einführung |
| [07 – Fernzugriff](docs/07-fernzugriff.md) | WireGuard über die Fritzbox, DS-Lite-Prüfung, DynDNS |
| [08 – Snapshots und Backups](docs/08-backups.md) | Snapshot-Test, täglicher Backup-Job, bekannte Einschränkungen |
| [09 – Gameserver](docs/09-gameserver.md) | Debian-VM mit Docker, Pelican Panel, Valheim und Project Zomboid |
| [10 – Störungsbericht Netzwerkausfall](docs/10-stoerung-netzwerkausfall.md) | Systematische Fehlersuche bei einem Verbindungsverlust |

## Stand

| Bereich | Stand |
|---|---|
| Hardware | erledigt, defektes RAM-Modul ersetzt |
| Proxmox VE | erledigt (Version 9.2.2) |
| AdGuard Home | im Testbetrieb auf einzelnen Geräten |
| Fernzugriff (WireGuard, DynDNS) | erledigt |
| Gameserver | Valheim und Project Zomboid laufen, Minecraft geplant |
| Backups | vorläufig auf derselben SSD, externes Laufwerk fehlt |
| Jellyfin | geplant |

### Als Nächstes

- externes Laufwerk für Backups und Medien, Umsetzung der 3-2-1-Regel
- AdGuard Home nach der Testphase für das ganze Heimnetz aktivieren
- Jellyfin mit Hardware-Transkodierung über Intel Quick Sync
- Stromverbrauch messen und optimieren (C-States, CPU-Governor)

Letzte Aktualisierung: 03.10.2026

---

### In English

This repository documents my homelab: a used Lenovo ThinkStation running
Proxmox VE, hosting a network-wide DNS filter (AdGuard Home) and game servers
(Valheim, Project Zomboid) managed with Pelican Panel in a Docker VM. Remote
administration runs exclusively through WireGuard; only game ports are exposed.
The documentation (in German) focuses on the reasoning behind each decision and
on documented troubleshooting, including a RAM defect found during burn-in
testing and a network outage traced down to a faulty cable connection.
