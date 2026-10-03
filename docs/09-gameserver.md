# 09 – Gameserver: VM, Docker, Pelican Panel, Valheim und Project Zomboid

**Kurz gesagt:** Alle Spielserver laufen in einer einzigen Debian-VM als Docker-Container und werden über
das Pelican Panel verwaltet. Weil immer nur ein Spiel gleichzeitig läuft, ist das deutlich
sparsamer als eine VM pro Spiel. Inzwischen laufen Valheim und Project Zomboid. Auf dem Weg
dorthin gab es drei Probleme, darunter ein Docker-Image, das es nach einer Umbenennung des
Projekts schlicht nicht mehr gab.

Die Gameserver sind einer der Hauptgründe für das Projekt. Ziel ist, für bis zu
vier Spieler wechselnd Valheim, Minecraft und Project Zomboid bereitzustellen,
ohne für jedes Spiel einen eigenen Server pflegen zu müssen. Dieses Kapitel
beschreibt den Aufbau von der VM bis zum ersten laufenden Valheim-Server.

## Architekturentscheidungen

**Panel statt Handarbeit.** Ich hatte zunächst überlegt, die Server direkt über
SteamCMD und systemd einzurichten. Das hätte mir mehr über Linux-Dienste
beigebracht, bedeutet aber drei getrennt zu pflegende Dienste. Ich habe mich
deshalb für **Pelican Panel** entschieden, der aktiv
gepflegte Nachfolger von Pterodactyl (Stand 2026 in der Beta). Vorteile:
Starten und Stoppen per Klick, Konsole und Dateiverwaltung im Browser, Backups
je Spielserver, eigene Zugänge für Mitspieler ohne SSH-Zugriff.

**VM statt LXC.** Docker in einem LXC-Container funktioniert, bringt aber
Probleme mit Berechtigungen und Netzwerk mit sich. Für Docker ist die VM der
saubere Weg.

**Eine VM für alle Spiele.** Der Arbeitsspeicher einer laufenden VM ist
weitgehend belegt, auch wenn der Dienst darin ungenutzt ist. Gestoppte
Docker-Container belegen dagegen nichts. Da immer nur ein Spiel gleichzeitig
gespielt wird, ist eine gemeinsame VM mit Panel die sparsamste Lösung.

Aufbau:

```
Proxmox
└── VM 200 „gameserver" (Debian 13)
    └── Docker
        ├── Pelican Panel (Container)
        ├── Wings (Binary, systemd-Dienst)
        └── Spielserver (je ein Docker-Container)
```

## ISO beschaffen

*local (pve) → ISO-Images → Von URL herunterladen*. Das Feld erwartet die
**direkte Adresse der ISO-Datei**, nicht die Startseite des Projekts. Verwendet
wurde das Debian-13-netinst-Image für amd64 aus dem Verzeichnis
`https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/`.

Optional lässt sich unter *Erweitert* eine SHA256-Prüfsumme hinterlegen, die
Proxmox nach dem Download vergleicht. So fällt ein beschädigter oder
manipulierter Download auf, bevor daraus ein System installiert wird.

## VM anlegen

| Reiter | Einstellung | Wert | Begründung |
|---|---|---|---|
| Allgemein | VM-ID / Name | 200 / `gameserver` | 100er für Container, 200er für VMs |
| OS | ISO | Debian 13 netinst | |
| System | Maschine / BIOS | q35 / OVMF (UEFI) + EFI-Datenträger | aktueller Standard |
| System | QEMU-Agent | aktiviert | Proxmox kann IP anzeigen und sauber herunterfahren |
| Disks | Bus / Größe | VirtIO SCSI single / 60 GB, Discard an | Discard gibt gelöschten Platz auf der SSD frei |
| CPU | Kerne / Typ | 4 / `host` | `host` gibt die echten CPU-Funktionen durch |
| Speicher | RAM | 8192 MB, Ballooning aus | fester Speicher ist für Gameserver berechenbarer |
| Netzwerk | Modell | VirtIO (paravirtualisiert) | schnellste Variante |

## Debian-Installation

Wichtige Unterscheidung: „Graphical install" im Bootmenü betrifft nur den
Installer. Ob das fertige System eine Oberfläche bekommt, entscheidet erst die
**Softwareauswahl** am Ende. Dort habe ich „Debian desktop environment" und GNOME
**abgewählt**; übrig blieben nur SSH-Server und Standard-Systemwerkzeuge.

| Einstellung | Wert | Begründung |
|---|---|---|
| Domain | `fritz.box` | passend zum übrigen Netz |
| Partitionierung | geführt, alle Dateien auf einer Partition | die virtuelle Platte ist jederzeit vergrößerbar; getrennte Partitionen bringen hier keinen Vorteil |
| Verschlüsselung | kein verschlüsseltes LVM | würde bei jedem Start eine Passphrase erfordern, untauglich für einen unbeaufsichtigten Server |
| weiteres Installationsmedium | nein | |
| Spiegelserver | `deb.debian.org` | |

## Problem 1: VM bezog Adresse per DHCP

**Symptom:** Nach der Installation hatte die VM die Adresse `192.168.178.174`
statt der geplanten festen Adresse.

**Ursache:** Der Debian-Installer richtet die Netzwerkschnittstelle
standardmäßig per DHCP ein.

**Lösung:** Statische Konfiguration in `/etc/network/interfaces`:

```ini
allow-hotplug ens18
iface ens18 inet static
    address 192.168.178.13/24
    gateway 192.168.178.1
```

Den Schnittstellennamen (`ens18` bei VirtIO) vorher mit `ip a` prüfen.

## Problem 2: Namensauflösung nach Neustart defekt

**Symptom:** `ping deb.debian.org` meldete „Temporärer Fehler bei der
Namensauflösung".

**Ursache:** `/etc/resolv.conf` war von `dhcpcd` erzeugt worden. Nach der
Umstellung auf statische Konfiguration entfernte dieser beim Neustart alle
Nameserver-Einträge; übrig blieben nur Kommentarzeilen.

**Lösung:**

```bash
echo "nameserver 192.168.178.1" > /etc/resolv.conf
```

Ein anschließendes `systemctl disable --now dhcpcd` schlug mit „Unit
dhcpcd.service does not exist" fehl, der Dienst war also nicht mehr aktiv. Die
Datei blieb danach dauerhaft bestehen.

Hier kann später auf `192.168.178.11` (AdGuard) umgestellt werden. Während der
Bauphase habe ich bewusst die Fritzbox eingetragen, um nicht zwei Abhängigkeiten
gleichzeitig zu haben.

**Lehre:** Wer von DHCP auf statisch umstellt, muss auch an den DNS-Server
denken. Die Adresse allein macht noch keine funktionierende Netzwerkanbindung.

## SSH-Zugang

Den Login als `root` per SSH lehnt Debian standardmäßig ab. Das ist eine
sinnvolle Voreinstellung, da `root` der einzige Benutzername ist, den jeder
Angreifer kennt. Die Anmeldung erfolgt daher mit dem normalen Benutzer und
anschließend `su -`.

Empfehlung für den Dauerbetrieb (auf dem Client auszuführen, nicht auf dem
Server):

```bash
ssh-keygen -t ed25519
ssh-copy-id benutzer@192.168.178.13
```

## Docker installieren

Bewusst über die **offizielle signierte Paketquelle**, nicht über ein
Installationsskript. Vorteil: Updates laufen künftig automatisch über `apt`
mit, und es wird kein ungeprüfter Code als root ausgeführt. (Gegenbeispiel: Die
AdGuard-Installation in Kapitel 06 nutzt ein Installer-Skript.)

```bash
apt update && apt install -y ca-certificates curl gnupg

install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" > /etc/apt/sources.list.d/docker.list

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
docker run --rm hello-world
```

Während der Installation erscheinen Meldungen des Typs
`systemd-ssh-generator: Failed to query local AF_VSOCK CID`. VSOCK ist eine
Kommunikationsschnittstelle zwischen VM und Host, die hier nicht konfiguriert
ist. Die Meldung ist ohne Auswirkung.

## Pelican Panel

`/opt/pelican/compose.yml`:

```yaml
services:
  panel:
    image: ghcr.io/pelican/panel:latest
    restart: always
    ports:
      - "80:80"
      - "443:443"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    volumes:
      - pelican-data:/pelican-data
      - pelican-logs:/var/www/html/storage/logs
    environment:
      XDG_DATA_HOME: /pelican-data
      APP_URL: "http://192.168.178.13"
      ADMIN_EMAIL: "mail@example.com"

volumes:
  pelican-data:
  pelican-logs:

networks:
  default:
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

`APP_URL` verwendet `http://` und die feste IP-Adresse: Im Heimnetz wird kein
Zertifikat benötigt, der Zugriff von außen läuft über WireGuard (Kapitel 07).

Beim ersten Start erzeugt der Container einen Verschlüsselungsschlüssel:

```bash
cd /opt/pelican
docker compose up -d
docker compose logs panel | grep 'Generated app key:'
```

> **Sicherheitshinweis:** Der App-Key gehört in den Passwortmanager, nicht in
> die Dokumentation und nicht ins Repository. Ohne ihn lassen sich
> verschlüsselte Daten des Panels nach einer Wiederherstellung nicht mehr lesen.

## Problem 3: Docker-Image nicht auffindbar

**Symptom:**

```
Error response from daemon: error from registry: denied
```

**Ursache:** Die Pelican-Organisation auf GitHub wurde am 17.08.2026 von
`pelican-dev` nach `pelican` umbenannt. Die GitHub-Registry leitet bei
Umbenennungen nicht weiter, das alte Image existiert also schlicht nicht mehr.
Zum Zeitpunkt der Installation enthielten Teile der Dokumentation noch die
alten Pfade.

**Lösung:** `ghcr.io/pelican/panel:latest` statt `ghcr.io/pelican-dev/panel`.
Gleiches gilt für Wings.

**Lehre:** Registry-Fehler wie „denied" oder „NAME_UNKNOWN" bedeuten häufig
nicht „kein Zugriff", sondern „existiert unter diesem Namen nicht (mehr)".
Selbst offizielle Dokumentation kann hinter dem Projekt herhinken.

## Installationsassistent

Aufruf unter `http://192.168.178.13/installer`. Beim ersten Start laufen
Datenbankmigrationen; währenddessen ist das Panel kurzzeitig nicht erreichbar.

| Schritt | Wahl | Begründung |
|---|---|---|
| Datenbank | SQLite | für wenige Spieler ausreichend, spart einen eigenen Datenbankcontainer |
| Cache / Session / Queue | Vorgaben (Filesystem / Filesystem / Database) | kein Redis nötig |
| Eggs | Minecraft: Paper, Vanilla, Fabric, Forge; Games Steamcmd: Valheim, Project Zomboid | geplante Spiele |
| Admin-Konto | eigener Zugang | |

Ein „Egg" ist eine Vorlage für ein Spiel: verwendetes Docker-Image,
Installationsschritte, Startbefehl und Variablen. Eggs sind reine
Datenbankeinträge und laden nichts herunter.

## Wings

Wings ist der Dienst, der auf dem Knoten tatsächlich die Spielserver-Container
startet und verwaltet. Das Panel selbst gibt nur Anweisungen.

```bash
mkdir -p /etc/pelican
curl -Lo /usr/local/bin/wings https://github.com/pelican/wings/releases/latest/download/wings_linux_amd64
chmod u+x /usr/local/bin/wings
wings version        # Unterbefehl, nicht --version
```

Knoten im Panel anlegen (*Admin → Nodes → Create Node*):

| Einstellung | Wert | Begründung |
|---|---|---|
| Name | `local` | |
| FQDN | 192.168.178.13 | |
| SSL | deaktiviert | Panel läuft über HTTP, beide müssen übereinstimmen |
| Daemon Port | 8080 | |
| SFTP Port | 2022 | |
| Daemon Base Directory | `/var/lib/pelican/volumes` | hier liegen später die Spieldaten |
| Memory Limit | 6144 MiB | lässt dem Betriebssystem der VM Spielraum |
| Disk Limit | 40000 MiB | |
| Overallocate | 0 % | der Knoten darf nicht mehr vergeben als vorhanden |
| CPU | Unlimited | nur ein Spielserver gleichzeitig, darf alle Kerne nutzen |

Die Konfiguration wird **nicht** von Hand geschrieben. Das Panel zeigt im Reiter
*Configuration* einen Befehl mit Token, der `/etc/pelican/config.yml` erzeugt:

```bash
cd /etc/pelican && wings configure --panel-url ... --token ... --node ...
```

> Der Token in diesem Befehl berechtigt zur Anmeldung des Knotens am Panel und
> gehört ebenfalls nicht in die Dokumentation.

Test im Vordergrund mit `wings --debug`. Erwartete Ausgabe: Konfiguration
geladen, Webserver auf `0.0.0.0:8080`, SFTP auf `0.0.0.0:2022`, anschließend
regelmäßige Anfragen des Panels an `/api/system/utilization` mit Status 200.

Für den Dauerbetrieb als systemd-Dienst, `/etc/systemd/system/wings.service`:

```ini
[Unit]
Description=Pelican Wings Daemon
After=docker.service
Requires=docker.service
PartOf=docker.service

[Service]
User=root
WorkingDirectory=/etc/pelican
LimitNOFILE=4096
PIDFile=/var/run/wings/daemon.pid
ExecStart=/usr/local/bin/wings
Restart=on-failure
StartLimitInterval=180
StartLimitBurst=30
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now wings
```

![Knotenübersicht im Pelican Panel](../assets/screenshots/pelican-node.png)

*Der Knoten `local` im Panel: Wings meldet sich als gesund und erreichbar, SSL
ist wie geplant deaktiviert. Die Adresse ist geschwärzt.*

## Allocations

Eine Allocation ist die Kombination aus IP-Adresse und Port, die der Knoten an
Spielserver vergeben darf. Angelegt unter *Admin → Nodes → local → Allocations*:

| IP | Ports | Spiel | Status |
|---|---|---|---|
| 192.168.178.13 | 2456–2458 | Valheim | angelegt |
| 192.168.178.13 | 25565 | Minecraft | geplant |
| 192.168.178.13 | 16261–16262 | Project Zomboid | angelegt |

Nicht zu verwechseln mit dem Feld *Allocations* unter „Feature Limits" bei der
Servererstellung: Dieses gibt an, wie viele zusätzliche Ports sich der
Serverbesitzer selbst zuweisen darf (hier 0, da die Verwaltung ohnehin
administrativ erfolgt).

## Valheim-Server

| Einstellung | Wert |
|---|---|
| Egg | Valheim (Games Steamcmd) |
| Docker-Image | `ghcr.io/parkervcp/games:valheim` (vom Egg gesetzt) |
| Memory | 4096 MiB |
| Disk | 10000 MiB |
| CPU | unbegrenzt |
| Primärer Port | 2456 |
| OOM Killer | deaktiviert |
| Swap | deaktiviert |

Valheim nutzt 2456 als Spielport und 2457 für die Serverabfrage.

Besonderheit bei den Egg-Variablen: Das Serverpasswort muss mindestens fünf
Zeichen haben und darf **nicht** im Servernamen vorkommen, sonst verweigert
Valheim den Start beziehungsweise Verbindungen.

Nach dem Anlegen lädt Wings das Docker-Image und anschließend die Serverdateien
über SteamCMD; der Status wechselt erst danach von *Installing* auf *Offline*.

## Project-Zomboid-Server

Als zweiten Server habe ich Project Zomboid über das gleichnamige Egg angelegt.
Primärer Port ist 16261, zusätzlich nutzt der Server 16262 für eine zweite
UDP-Verbindung; beides bestätigt die Konsole beim Start.

| Kennzahl im Betrieb | Wert |
|---|---|
| Arbeitsspeicher | ca. 5 GiB belegt von 6 GiB |
| Plattenplatz | ca. 7 GiB belegt von 20 GiB |
| CPU im Leerlauf | ca. 3 % |

Der Speicherbedarf bestätigt das Konzept „immer nur ein Server gleichzeitig":
Project Zomboid (6 GiB) und Valheim (4 GiB) zusammen würden die 8 GB der VM
übersteigen. Gestoppte Server belegen dagegen keinen Arbeitsspeicher.

![Konsole des Project-Zomboid-Servers im Pelican Panel](../assets/screenshots/pelican-konsole-project-zomboid.png)

*Konsole des laufenden Project-Zomboid-Servers mit Ressourcenanzeige. Die
Meldung „SERVER STARTED" und die Port-Angaben stehen am Ende des Logs.*

![Serverübersicht im Pelican Panel](../assets/screenshots/pelican-serverliste.png)

*Beide Server im Panel: Valheim gestoppt, Project Zomboid beim Start. Die
Adressen sind geschwärzt.*

## Portfreigabe

Fritzbox, *Internet → Freigaben → Portfreigaben*, Gerät `gameserver`
(192.168.178.13):

| Spiel | Ports | Protokoll |
|---|---|---|
| Valheim | 2456–2458 | UDP |
| Project Zomboid | 16261–16262 | UDP |

> Häufigste Fehlerquelle bei Valheim: Freigabe versehentlich als TCP angelegt.
> Die Oberfläche sieht dann korrekt aus, Verbindungen von außen scheitern aber.

Verwaltungsdienste (Proxmox, Pelican, SSH) werden bewusst **nicht**
freigegeben. Die Option „Exposed Host" ist zu vermeiden, sie würde das gesamte
Gerät ungefiltert ins Internet stellen.

## Stand

Der lokale Beitritt zum Valheim-Server über `192.168.178.13:2456` war
**erfolgreich**. Der Project-Zomboid-Server startet fehlerfrei.

Der Test von außerhalb des Heimnetzes steht noch aus. Er muss **ohne** aktiven
WireGuard-Tunnel erfolgen: Über den Tunnel befindet man sich im Heimnetz, und
die Portfreigabe würde gar nicht genutzt.

## Offene Punkte

- [ ] Beitritt von außen über `NAME.duckdns.org:2456` testen
- [ ] zweite Allocation (2457) dem Server zuweisen, falls der Eintrag in der
      Serverliste fehlt
- [x] Project-Zomboid-Server anlegen
- [x] Portfreigabe 16261–16262 (UDP) für Project Zomboid einrichten
- [ ] Beitritt zum Project-Zomboid-Server von außen testen
- [ ] Minecraft-Server (Paper) anlegen
- [ ] Sicherung der Weltdaten aus `/var/lib/pelican/volumes` in die
      Backup-Strategie aufnehmen
- [ ] SSH-Schlüssel einrichten
- [ ] DNS der VM auf AdGuard (`192.168.178.11`) umstellen

## Was ich dabei gelernt habe

- Fehlermeldungen wörtlich nehmen, aber nicht wörtlich verstehen: „denied" hieß
  hier nicht „kein Zugriff", sondern „gibt es unter diesem Namen nicht mehr".
  Auch offizielle Dokumentation kann hinter dem Projekt herhinken.
- Wer von DHCP auf eine statische Adresse umstellt, muss auch an den DNS-Server
  denken. Die Adresse allein macht noch keine funktionierende Anbindung.
- Software lieber über signierte Paketquellen installieren als über
  Installationsskripte. Updates laufen dann automatisch mit, und ich weiß, was
  als root ausgeführt wird.
- Die Ressourcenplanung aus [Kapitel 01](01-zielsetzung.md) hat sich im Betrieb
  bestätigt: Ein Panel mit Containern ist für wechselnde Spiele deutlich
  sparsamer als eine VM pro Spiel.

---

[← 08 – Snapshots und Backups](08-backups.md) · [Übersicht](../README.md) · [10 – Störungsbericht →](10-stoerung-netzwerkausfall.md)
