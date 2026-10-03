# 06 – AdGuard Home als LXC-Container

**Kurz gesagt:** Erster produktiver Dienst: AdGuard Home filtert als DNS-Server Werbung und Tracker
für alle Geräte im Netz. Ich betreibe ihn in einem schlanken LXC-Container und führe ihn
bewusst schrittweise ein, zunächst nur auf einzelnen Geräten. Die größte Hürde war am Ende
keine Serverkonfiguration, sondern eine Datenschutzeinstellung von macOS.

Erster produktiver Dienst auf dem Server. AdGuard Home arbeitet als
netzwerkweiter DNS-Filter: Geräte im Heimnetz fragen ihn nach Adressen, und
Anfragen an bekannte Werbe- und Trackerdomains werden nicht beantwortet,
sondern blockiert. Der Vorteil gegenüber Browser-Erweiterungen ist, dass der
Filter für alle Geräte gilt, auch für Smart-TVs und Apps auf dem Smartphone.

## Warum LXC und nicht VM

Für diesen Dienst habe ich bewusst einen **LXC-Container** statt einer VM gewählt.
Container teilen sich den Kernel des Hosts und benötigen dadurch deutlich
weniger Arbeitsspeicher und CPU-Zeit. Für einen kleinen, klar abgegrenzten
Linux-Dienst ohne besondere Kernel-Anforderungen ist das die passende
Betriebsart. Eine VM wäre hier reine Verschwendung.

## Container anlegen

Vorbereitung: Debian-Template über *local (pve) → CT-Templates → Templates*
herunterladen.

Anschließend über **Erstelle CT** mit folgenden Werten:

| Reiter | Einstellung | Wert |
|---|---|---|
| Allgemein | CT-ID | 100 |
| Allgemein | Hostname | `adguard` |
| Allgemein | Passwort | eigenes Root-Passwort für den Container |
| Template | Storage / Template | `local` / Debian-Standard-Template |
| Disks | Größe | 4 GB |
| CPU | Kerne | 1 |
| Speicher | RAM / Swap | 512 MB / 512 MB |
| Netzwerk | Bridge | `vmbr0` |
| Netzwerk | IPv4 | **statisch**, `192.168.178.11/24` |
| Netzwerk | Gateway | `192.168.178.1` |
| DNS | DNS-Server | `192.168.178.1` |

Zur DNS-Einstellung: Der Container braucht bei der Einrichtung selbst einen
funktionierenden DNS-Server, um Pakete herunterladen zu können. Dass er später
selbst DNS-Dienste anbietet, ändert daran nichts.

Die statische Adresse ist hier zwingend: Ein DNS-Server, dessen Adresse sich
ändert, ist im Router nicht sinnvoll eintragbar.

## Installation

In der Container-Konsole als `root`:

```bash
# System aktualisieren, curl nachinstallieren (im Minimal-Template nicht enthalten)
apt update && apt full-upgrade -y
apt install -y curl ca-certificates

# offizieller Installer
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
```

Das Skript legt die Anwendung unter `/opt/AdGuardHome` ab und richtet einen
systemd-Dienst ein, der beim Start automatisch mitläuft.

> **Sicherheitshinweis:** Ein Skript direkt aus dem Netz in die Shell zu leiten
> bedeutet, ungeprüften Code mit Root-Rechten auszuführen. Bei der offiziellen
> Quelle des Projekts ist das vertretbar; bei beliebigen Anleitungen aus dem
> Netz sollte das Skript vorher heruntergeladen und gelesen werden.

## Einrichtungsassistent

Erreichbar unter `http://192.168.178.11:3000` (ohne HTTPS, eigener Port).

| Einstellung | Wert |
|---|---|
| Admin-Interface | alle Schnittstellen, Port 80 |
| DNS-Server | alle Schnittstellen, Port 53 |
| Benutzer / Passwort | eigenes Konto für die Weboberfläche |

Nach Abschluss ist die Oberfläche unter `http://192.168.178.11` erreichbar, der
Port 3000 wird nicht mehr benötigt. Der DNS-Dienst startet erst, wenn der
Assistent vollständig durchlaufen wurde.

## Funktionsprüfung

### Dienststatus im Container

```bash
systemctl status AdGuardHome
ss -tulpn | grep :53
```

Erwartet: Dienst `active (running)`, Port 53 auf TCP und UDP belegt durch den
Prozess `AdGuardHome`.

### Auflösung von außen

```bash
dig @192.168.178.11 google.com        # liefert eine reguläre IP-Adresse
dig @192.168.178.11 doubleclick.net   # liefert 0.0.0.0 -> Filter greift
```

## Aufgetretenes Problem: Timeout trotz laufendem Dienst

Mein erster `dig`-Aufruf vom Mac scheiterte:

```
;; connection timed out; no servers could be reached
```

Auffällig war der Widerspruch: Die Weboberfläche des Containers war im Browser
problemlos erreichbar, und im Log war die erfolgreiche Anmeldung protokolliert.
Der Container war also erreichbar und der Dienst lief. Die Prüfungen im
Container bestätigten, dass Port 53 korrekt belegt war.

**Ursache:** Die Sicherheitseinstellungen von macOS. Anwendungen benötigen eine
explizite Freigabe für den Zugriff auf das lokale Netzwerk, zu finden unter
*Systemeinstellungen → Datenschutz & Sicherheit → Lokales Netzwerk*. Ohne diese
Freigabe für das Terminal laufen DNS-Anfragen an lokale Adressen ins Leere,
während der Browser als bereits freigegebene Anwendung funktioniert.

**Lehre daraus:** Die Fehlersuche von unten nach oben (Erreichbarkeit → Dienst →
Port → Client) hat verhindert, dass an einer korrekt konfigurierten
Serverinstallation herumgeschraubt wird. Der Widerspruch „Browser geht, Terminal
nicht" war der entscheidende Hinweis, dass die Ursache auf der Clientseite
liegen muss.

## Einführungsstrategie

Ich aktiviere den Filter **nicht** sofort im Router für alle Geräte, sondern
zunächst nur auf einem einzelnen Rechner, durch manuellen Eintrag des
DNS-Servers unter *Systemeinstellungen → Netzwerk → Details → DNS*.

Begründung: Ein fehlerhaft filternder DNS-Server legt im schlechtesten Fall die
Internetnutzung des gesamten Haushalts lahm. Ein mehrtägiger Testbetrieb auf
einem Gerät erlaubt es, Fehlblockaden in Ruhe zu erkennen und Ausnahmen
einzurichten, bevor andere Personen betroffen sind. Vor der Umstellung des
Routers wird zusätzlich mit dem Haushalt gesprochen.

### Erste Messwerte

Nach kurzer Testnutzung mit einem einzelnen Client:

| Kennzahl | Wert |
|---|---|
| DNS-Anfragen | 157 |
| durch Filter blockiert | 1 |
| Ø Verarbeitungszeit | 22 ms |

Die Blockierungsquote ist zu diesem Zeitpunkt nicht aussagekräftig, da
überwiegend Testabfragen enthalten sind. Erfahrungsgemäß pendelt sie sich im
normalen Betrieb im Bereich von etwa 10 bis 20 Prozent ein.

### Stand nach einigen Tagen Testbetrieb

![AdGuard-Home-Dashboard](../assets/screenshots/adguard-dashboard.png)

*Dashboard nach einigen Tagen mit zwei Test-Clients. Die Client-Adressen sind
geschwärzt.*

| Kennzahl (letzte 24 h) | Wert |
|---|---|
| Clients | 2 |
| DNS-Anfragen | 3.624 |
| durch Filter blockiert | 39 (ca. 1 %) |
| Ø Verarbeitungszeit | 40 ms |

Die Quote liegt weiterhin deutlich unter dem erwarteten Bereich. Ob das an der
zurückhaltenden Filterauswahl oder am Nutzungsprofil der Testgeräte liegt,
beobachte ich weiter, bevor ich Blocklisten ergänze.

## Offene Punkte

- [ ] mehrtägiger Testbetrieb auf einem Client
- [ ] Router umstellen (Fritzbox: *Internet → Zugangsdaten → DNS-Server*)
- [ ] Entscheidung zum sekundären DNS-Server dokumentieren
- [ ] ggf. weitere Blocklisten ergänzen (zurückhaltend, um Fehlblockaden zu vermeiden)

### Zur Entscheidung über den sekundären DNS-Server

Im Router lässt sich ein zweiter DNS-Server hinterlegen. Die Entscheidung ist
ein Zielkonflikt:

- **öffentlicher Server als zweiter Eintrag** (z. B. 9.9.9.9): Bei Ausfall des
  Containers bleibt das Internet nutzbar, der Filter wird aber umgangen, sobald
  AdGuard verzögert antwortet.
- **kein oder derselbe Server als zweiter Eintrag**: Der Filter greift
  zuverlässig, bei einem Ausfall ist im Haushalt jedoch kein DNS mehr verfügbar.

Für die Bauphase ist die erste Variante vorgesehen, da der Server häufig neu
gestartet wird. Nach Erreichen eines stabilen Zustands ist eine Umstellung zu
prüfen, idealerweise mit einer zweiten AdGuard-Instanz auf separater Hardware
als Ausfallsicherung.

## Was ich dabei gelernt habe

- Für einen kleinen, klar abgegrenzten Dienst ist ein LXC-Container die richtige
  Wahl. Eine VM hätte nur Ressourcen gekostet.
- Widersprüche wie „Browser geht, Terminal nicht" sind bei der Fehlersuche die
  wertvollsten Hinweise. Sie zeigen, auf welcher Seite die Ursache liegt.
- Ein Dienst, von dem das Internet des ganzen Haushalts abhängt, braucht eine
  andere Einführung als ein Experiment: erst testen, dann mit den Betroffenen
  sprechen, dann umstellen.

---

[← 05 – Netzwerkkonzept](05-netzwerk.md) · [Übersicht](../README.md) · [07 – Fernzugriff →](07-fernzugriff.md)
