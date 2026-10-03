# 10 – Störungsbericht: Server aus dem Netz verschwunden

**Kurz gesagt:** Der Server war plötzlich aus der Ferne nicht mehr erreichbar. Statt an der
Konfiguration zu drehen, habe ich Schicht für Schicht eingegrenzt und bin am Ende beim
Netzwerkkabel gelandet. Der Bericht zeigt das Vorgehen Schritt für Schritt.

Erster echter Ausfall im Betrieb. Er ist hier als eigenes Kapitel festgehalten,
weil die Diagnose methodisch verlief und das Ergebnis lehrreich ist: Die Ursache
lag nicht in der Software, an der man zuerst zu schrauben geneigt wäre, sondern
auf der untersten Ebene.

## Symptom

Die Proxmox-Oberfläche war aus der Ferne über den WireGuard-Tunnel nicht mehr
erreichbar. Der Browser meldete `ERR_ADDRESS_UNREACHABLE`.

## Eingrenzung

Ich bin von unten nach oben vorgegangen und habe pro Schritt nur eine Frage
beantwortet:

| Schritt | Beobachtung | Schlussfolgerung |
|---|---|---|
| `ping 192.168.178.1` vom Client | antwortet | Tunnel funktioniert, Heimnetz erreichbar |
| `ping` auf .10 / .11 / .13 vom Client | keine Antwort | nicht ein einzelner Dienst betroffen, sondern der Host |
| Fehlermeldungen kamen von 192.168.178.201 | eigene Tunneladresse | Pakete verlassen den Tunnel korrekt |
| `uptime` auf dem Host | 2 Tage 45 Minuten | **kein Absturz, kein Neustart** |
| `ip r` | `default via 192.168.178.1 dev vmbr0` | Routing korrekt konfiguriert |
| `ping 192.168.178.1` vom Host | „Destination Host Unreachable" | keine ARP-Antwort vom Gateway |
| `ip neigh show` | Eintrag für .1 auf `FAILED`, übrige Einträge `STALE` | gezielt das Gateway betroffen |
| `ping 192.168.178.11` vom Host | 0,03 ms, 0 % Verlust | Bridge und interner Verkehr einwandfrei |
| `ethtool nic0` | `Link detected: yes`, 1000 Mb/s, Full Duplex | aus Sicht des Servers besteht eine Verbindung |
| Fritzbox, *Heimnetz → Netzwerk* | Gerät unter **ungenutzten Verbindungen** | aus Sicht des Routers besteht **keine** Verbindung |

Auffällig war zusätzlich, dass der Eintrag in der Fritzbox nicht mehr `pve`
hieß, sondern den alten, aus der Windows-Zeit des Geräts stammenden Namen
`DESKTOP-R908DD8` trug. Die MAC-Adresse entsprach der Netzwerkkarte des Servers.

Erfolglos versucht habe ich, den Nachbarschaftscache mit
`ip neigh flush dev vmbr0` zu leeren.

## Ursache und Lösung

Die beiden Seiten hatten eine widersprüchliche Sicht auf dieselbe Verbindung:
Der Server meldete einen bestehenden Link, der Router sah das Gerät als nicht
verbunden. Das deutet auf ein Problem auf der physischen Ebene hin – Kabel,
Stecker oder Port.

**Lösung: Netzwerkkabel abziehen und wieder einstecken.** Danach war der Server
sofort wieder erreichbar.

Die genaue Ursache (Stecker mit Wackelkontakt, Port der Fritzbox oder
Energiesparfunktion der Netzwerkkarte) ist noch nicht abschließend geklärt,
siehe Folgemaßnahmen.

## Was ich dabei gelernt habe

- Die Eingrenzung von unten nach oben hat verhindert, dass ich an einer korrekt
  konfigurierten Software herumschraube und dabei neue Fehler einbaue.
- `uptime` prüfe ich inzwischen als Erstes: Sie unterscheidet einen Absturz von
  einem reinen Verbindungsverlust und spart damit einen ganzen Zweig der
  Fehlersuche.
- Widersprechen sich zwei Beteiligte in ihrer Sicht auf dieselbe Verbindung, ist
  die physische Ebene der erste Verdacht.
- Vor Änderungen an der Konfiguration kommt der Blick aufs Kabel.

## Folgemaßnahmen

- [ ] Stecker auf eine abgebrochene Rastnase prüfen, ggf. Kabel ersetzen
- [ ] alten Eintrag `DESKTOP-R908DD8` in der Fritzbox löschen oder in `pve`
      umbenennen
- [ ] DHCP-Bereich der Fritzbox prüfen (*Heimnetz → Netzwerk →
      Netzwerkeinstellungen → IPv4-Adressen*) und sicherstellen, dass die
      statisch vergebenen Adressen .10 bis .13 außerhalb liegen

---

[← 09 – Gameserver](09-gameserver.md) · [Übersicht](../README.md)
