# 07 – Fernzugriff per WireGuard und DynDNS

**Kurz gesagt:** Ich verwalte den Server aus meiner eigenen Wohnung über einen WireGuard-Tunnel, den die
Fritzbox am Serverstandort bereitstellt. Verwaltungsoberflächen bleiben damit komplett aus
dem Internet heraus. Ein DuckDNS-Name sorgt dafür, dass der Anschluss trotz wechselnder
IP-Adresse immer unter demselben Namen erreichbar ist.

Der Server steht bei meinen Eltern, genutzt und verwaltet wird er aber auch aus
meiner eigenen Wohnung. Dieses Kapitel beschreibt, wie der Zugriff von außen
eingerichtet wurde: ein VPN-Tunnel über die Fritzbox für die Administration und
ein DynDNS-Name, damit der Anschluss trotz wechselnder IP-Adresse unter einem
festen Namen erreichbar bleibt.

## Ausgangslage und Entscheidung

Naheliegend wäre gewesen, das Pelican-Panel (siehe Kapitel 09) über eine
Portfreigabe direkt aus dem Internet erreichbar zu machen.

**Ich habe mich dagegen entschieden.** Ein Gameserver-Panel kann Dateien hochladen, Befehle
ausführen und Container starten. Im Internet exponiert wäre jede Sicherheitslücke
darin ein direkter Zugang zum Server. Hinzu käme der Aufwand für Domain,
Zertifikat und zusätzliche Absicherung. Stattdessen nutze ich ein VPN: Wer
administriert, kommt ins Heimnetz, statt dass Dienste nach außen gestellt werden.

Geprüfte Varianten:

| Variante | Vorteil | Nachteil |
|---|---|---|
| Tailscale | kein Port-Forwarding nötig, funktioniert auch bei DS-Lite | zusätzlicher Dienst, Abhängigkeit von einem Drittanbieter |
| WireGuard in der Fritzbox | keine Zusatzsoftware auf dem Server, volle Kontrolle | setzt eine erreichbare öffentliche IPv4-Adresse voraus |

Ich habe mich für **WireGuard über die Fritzbox** entschieden: Der Router ist
ohnehin vorhanden, auf dem Server läuft keine zusätzliche Software, und ich bin
von keinem Drittanbieter abhängig. Voraussetzung dafür war die in Kapitel 05
noch offene DS-Lite-Prüfung.

## Voraussetzungsprüfung (DS-Lite-Test)

Bei DS-Lite-Anschlüssen existiert keine eigene öffentliche IPv4-Adresse;
Portweiterleitungen und eingehende VPN-Verbindungen funktionieren dann nicht.

Verfahren: Die in der Fritzbox unter *Internet → Online-Monitor* angezeigte
IPv4-Adresse mit der Adresse vergleichen, die ein Dienst wie wieistmeineip.de
anzeigt.

| Fall | Bedeutung |
|---|---|
| beide Adressen identisch | echte öffentliche IPv4, WireGuard möglich |
| Router zeigt 100.64.x bis 100.127.x | DS-Lite / CGNAT, kein Port-Forwarding |
| Router zeigt nur IPv6 | DS-Lite |

**Ergebnis: beide Adressen identisch**, es liegt also eine echte öffentliche
IPv4-Adresse vor. Der Anschluss ist VDSL mit ca. 40 Mbit/s Upload.

## Einrichtung

Konfiguriert werden muss nur der Router am Standort des Servers. Am jeweiligen
Aufenthaltsort genügt die WireGuard-App; ein Eingriff in den dortigen Router ist
nicht nötig. Das funktioniert auch aus fremden WLANs und über Mobilfunk.

In der Fritzbox: *Internet → Freigaben → VPN (WireGuard) → Verbindung
hinzufügen → Einzelnes Gerät → Vereinfachte Einrichtung*. Die Box erzeugt eine
Konfigurationsdatei und einen QR-Code. Für jedes Gerät wird eine eigene
Verbindung angelegt (hier: Mac und Smartphone), damit sich ein verlorenes Gerät
einzeln sperren lässt.

Auf dem Mac: WireGuard-App öffnen, *Tunnel aus Datei importieren*, Schalter
aktivieren.

> **Sicherheitshinweis:** Die Konfigurationsdatei enthält den privaten
> Schlüssel. Wer sie besitzt, hat Zugang zum Heimnetz. Sie gehört nicht in die
> Cloud, nicht ins Repository und nicht in Chatverläufe. Die Fritzbox zeigt sie
> nur einmal an. Bei Verlust die Verbindung in der Fritzbox löschen, damit der
> Schlüssel ungültig wird.

## Test

Aussagekräftig ist der Test nur von außerhalb des Heimnetzes, also über
Mobilfunk mit abgeschaltetem WLAN. Im Heimnetz selbst würde der Aufruf auch ohne
Tunnel funktionieren und damit nichts beweisen.

Der Aufruf von `https://192.168.178.10:8006` über den Tunnel war
**erfolgreich**.

Im Tunnel erhält das Client-Gerät eine Adresse aus dem Heimnetz (beobachtet:
`192.168.178.201`). Das ist bei der Fehlersuche nützlich: Taucht diese Adresse
in Fehlermeldungen auf, haben die Pakete den Tunnel passiert (siehe Kapitel 10).

## DynDNS mit DuckDNS

Die öffentliche IP-Adresse wechselt bei Privatanschlüssen regelmäßig. Ohne
festen Namen müssten Mitspieler und der VPN-Endpunkt bei jedem Wechsel angepasst
werden. Ein DynDNS-Dienst ordnet einem festen Namen jeweils die aktuelle Adresse
zu; die Fritzbox meldet Änderungen selbständig.

Ich habe mich für den kostenlosen Dienst DuckDNS entschieden. Da er nicht in der
Anbieterliste der Fritzbox steht,
wird unter *Internet → Freigaben → DynDNS* der Anbieter *Benutzerdefiniert*
verwendet:

| Feld | Wert |
|---|---|
| Update-URL | `https://www.duckdns.org/update?domains=NAME&token=DEINTOKEN&ip=<ipaddr>` |
| Domainname | `NAME.duckdns.org` |
| Benutzername | beliebig (DuckDNS wertet ihn nicht aus, die Fritzbox verlangt aber einen Eintrag) |
| Kennwort | der DuckDNS-Token |

Die spitzen Klammern bei `<ipaddr>` sind ein Platzhalter, den die Fritzbox
selbst durch die aktuelle Adresse ersetzt; sie werden also wörtlich so
eingetragen. Die Authentifizierung erfolgt über den Token in der URL. Bei
manchen Fritzbox-Modellen funktioniert nur `http://` statt `https://`.

Test vom Client:

```bash
ping NAME.duckdns.org
```

Die aufgelöste Adresse muss der öffentlichen IP-Adresse des Anschlusses
entsprechen. **Erfolgreich.**

> **Sicherheitshinweis:** Der DuckDNS-Token ist wie ein Passwort zu behandeln.
> Wer ihn hat, kann den Domainnamen auf eine beliebige Adresse umbiegen und so
> Mitspieler oder den VPN-Client auf einen fremden Server lenken.

## Offene Punkte

- [ ] in der WireGuard-Konfiguration prüfen, ob als Endpunkt der DuckDNS-Name
      statt einer festen IP-Adresse eingetragen ist
- [ ] zweites Gerät (Smartphone) dauerhaft einrichten

## Was ich dabei gelernt habe

- Die wichtigste Entscheidung in diesem Kapitel war keine technische, sondern
  eine grundsätzliche: Ich hole den Administrator ins Heimnetz, statt
  Verwaltungsoberflächen ins Internet zu stellen. Das reduziert die
  Angriffsfläche auf einen einzigen, gut geprüften Dienst.
- Ein Test ist nur aussagekräftig, wenn er die tatsächliche Situation abbildet.
  Für den Fernzugriff heißt das: über Mobilfunk, nicht aus dem eigenen WLAN.
- Konfigurationsdateien mit privaten Schlüsseln und DynDNS-Tokens sind
  Zugangsdaten und gehören in den Passwortmanager, nicht in Repository oder
  Cloud.

---

[← 06 – AdGuard Home](06-adguard-home.md) · [Übersicht](../README.md) · [08 – Snapshots und Backups →](08-backups.md)
