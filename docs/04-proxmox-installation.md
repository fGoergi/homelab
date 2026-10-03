# 04 – Installation von Proxmox VE

**Kurz gesagt:** Proxmox VE 9.2.2 läuft auf ext4, mit fester Adresse im Heimnetz und dem kostenlosen
No-Subscription-Repository. Auf dem Weg dorthin gab es drei Stolpersteine: ein fehlerhaftes
Etcher, ein vergessener USB-Stick und das voreingestellte Enterprise-Repository.

Installierte Version: **Proxmox VE 9.2.2** (Basis: Debian 13 „Trixie")

## Installationsmedium erstellen

Den Bootstick habe ich unter macOS erstellt. Der übliche grafische Weg über
balenaEtcher schlug dabei mit folgender Meldung fehl:

```
Error opening source
Something went wrong while opening /Users/<user>/proxmox-ve_9.2-1.iso
Error: (0 , h.requestMetadata) is not a function
```

Es handelt sich um einen Fehler in Etcher selbst (JavaScript-Fehler in der
Anwendung), nicht um ein Problem mit dem ISO-Abbild. Gelöst habe ich es mit
`dd` im Terminal:

```bash
# 1. Stick identifizieren (Gerätepfad anhand der Größe verifizieren)
diskutil list external

# 2. Stick aushängen, aber nicht auswerfen
diskutil unmountDisk /dev/diskN

# 3. Abbild schreiben (rdisk statt disk ist deutlich schneller)
sudo dd if=/Pfad/zu/proxmox-ve_9.2-1.iso of=/dev/rdiskN bs=1m

# 4. Auswerfen
diskutil eject /dev/diskN
```

`N` ist durch die tatsächliche Nummer zu ersetzen. **Achtung:** `dd`
überschreibt das angegebene Gerät vollständig und ohne Rückfrage.

macOS meldet nach dem Schreiben, der Datenträger sei nicht lesbar, und bietet
eine Initialisierung an. Diese Meldung ist mit *Ignorieren* zu bestätigen, da
macOS mit dem Linux-Dateisystem nichts anfangen kann. Der Stick ist trotzdem
bootfähig.

Unter Windows ist Rufus die einfachere Alternative; dort muss beim
entsprechenden Dialog der **DD-Abbild-Modus** gewählt werden, da Proxmox im
ISO-Modus nicht bootet.

## Installation

Gestartet über das Boot-Menü (bei Lenovo F12; alternativ Enter für das
*Startup Interrupt Menu*, F1 für das BIOS). Falls das Zeitfenster zu kurz ist,
lässt sich das UEFI unter Windows auch über
*Einstellungen → System → Wiederherstellung → Erweiterter Start →
Problembehandlung → Erweiterte Optionen → UEFI-Firmwareeinstellungen* erreichen.

Gewählte Optionen:

| Einstellung | Wert | Begründung |
|---|---|---|
| Installationsart | Graphical Install | — |
| Zieldatenträger | 512 GB NVMe-SSD | einziger verbauter Datenträger |
| Dateisystem | ext4 | ZFS bietet auf einem einzelnen Datenträger keine Redundanz und benötigt deutlich mehr RAM; bei aktuell 16 GB nicht sinnvoll |
| Hostname | `pve` | — |
| IP-Adresse | 192.168.178.10/24 | feste Adresse außerhalb des DHCP-Bereichs |
| Gateway | 192.168.178.1 | Router |
| DNS | 192.168.178.1 | vorläufig Router, später AdGuard Home |

Der Installer schlägt zunächst die per DHCP bezogene Adresse vor. Diese habe
ich durch die geplante feste Adresse ersetzt. Das Suffix `/24` muss dabei erhalten
bleiben.

### Aufgetretenes Problem: „/boot file not found"

Nach dem Abschluss der Installation und dem automatischen Neustart erschien
diese Fehlermeldung. Ursache war der noch eingesteckte USB-Stick, von dem das
System erneut zu booten versuchte. Nach dem Abziehen des Sticks startete
Proxmox normal.

Falls der Fehler bestehen bleibt, ist die wahrscheinlichste Ursache ein
Wechsel zwischen UEFI- und Legacy-Boot-Modus zwischen Installation und Start.
In dem Fall im BIOS auf *UEFI only* stellen und die SSD in der Bootreihenfolge
nach vorn setzen.

## Erster Zugriff auf die Weboberfläche

```
https://192.168.178.10:8006
```

Sowohl `https` als auch der Port `8006` sind zwingend erforderlich. Beim ersten
Aufruf warnt der Browser vor dem Zertifikat, da Proxmox ein selbstsigniertes
Zertifikat verwendet. Im lokalen Netz ist das unproblematisch; die Warnung wird
über *Erweitert → Weiter zu …* übergangen.

Anmeldung als Benutzer `root` mit dem bei der Installation vergebenen Passwort,
Realm *Linux PAM standard authentication*.

![Proxmox-Weboberfläche](../assets/screenshots/proxmox-uebersicht.png)

*Die Proxmox-Oberfläche im laufenden Betrieb: Knoten `pve` mit dem
AdGuard-Container (CT 100) und der Gameserver-VM (VM 200), nach dem Einbau des
Ersatzmoduls wieder mit rund 32 GB RAM.*

## Paketquellen anpassen

Direkt nach der Installation schlug die Aktualisierung der Paketdatenbank fehl:

```
Fehler: command 'apt-get update' failed
```

Ursache: Proxmox ist standardmäßig auf das **Enterprise-Repository**
konfiguriert, das ein kostenpflichtiges Subscription-Abo voraussetzt. Für
private Nutzung ist das kostenlose No-Subscription-Repository vorgesehen.

Vorgehen über *Knoten pve → Updates → Repositories*:

1. Eintrag `pve-enterprise` auswählen und **deaktivieren**
2. ggf. vorhandenes Ceph-Enterprise-Repository ebenfalls deaktivieren
3. über **Hinzufügen** das Repository **No-Subscription** ergänzen
4. den Warnhinweis bestätigen

Anschließend lief `apt-get update` fehlerfrei durch:

```
Hit:1 http://deb.debian.org/debian trixie InRelease
Hit:2 http://security.debian.org/debian-security trixie-security InRelease
Hit:3 http://deb.debian.org/debian trixie-updates InRelease
Hit:4 http://download.proxmox.com/debian/pve trixie InRelease
TASK OK
```

Der Hinweis auf die fehlende Subscription beim Login bleibt bestehen und kann
ignoriert werden; der Funktionsumfang ist davon nicht betroffen.

## Nächste Schritte

- [x] Container-Template herunterladen (*local → CT-Templates*)
- [x] AdGuard Home als LXC-Container einrichten ([Kapitel 06](06-adguard-home.md))
- [x] Backup-Job einrichten, vorläufig auf der Systemplatte ([Kapitel 08](08-backups.md))
- [ ] Zustellung der E-Mail-Benachrichtigungen testen
- [ ] Backup-Ziel auf ein externes Laufwerk umziehen
- [ ] BIOS-Energieoptionen (C-States) prüfen und CPU-Governor setzen

## Was ich dabei gelernt habe

- Wenn ein Werkzeug versagt, lohnt ein genauer Blick auf die Fehlermeldung.
  „is not a function" ist ein Programmfehler in der Anwendung und kein Hinweis
  auf ein defektes ISO-Abbild.
- `dd` ist mächtig und gnadenlos. Den Gerätepfad prüfe ich vorher immer anhand
  der Größe, denn ein Tippfehler überschreibt ohne Rückfrage die falsche Platte.
- Das voreingestellte Enterprise-Repository erklärt die meisten
  „apt-get update failed"-Meldungen bei frischen Proxmox-Installationen.

---

[← 03 – Eingangstest](03-eingangstest.md) · [Übersicht](../README.md) · [05 – Netzwerkkonzept →](05-netzwerk.md)
