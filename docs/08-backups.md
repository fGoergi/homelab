# 08 – Snapshots und Backups

**Kurz gesagt:** Der Server ist gegen meine eigenen Fehler (Snapshots) und gegen Datenverlust
(täglicher Backup-Job) abgesichert. Das Backup ist bewusst eine Zwischenlösung: Es liegt noch auf derselben SSD und
schützt deshalb nicht gegen einen Plattenausfall.

Mit AdGuard Home und der Gameserver-VM laufen inzwischen Dienste, deren
Neuaufbau Stunden kosten würde. Dieses Kapitel beschreibt, wie sich der Server
gegen eigene Fehlkonfiguration und Datenverlust absichert.

## Snapshot und Backup – die Unterscheidung

Beide Begriffe werden oft vermischt, erfüllen aber verschiedene Zwecke:

| | Snapshot | Backup |
|---|---|---|
| Zweck | Zustand zum Zurückspringen vor riskanten Änderungen | Wiederherstellung nach Verlust |
| Ort | gleiche Platte | kann extern liegen |
| schützt gegen | Fehlkonfiguration | zusätzlich Plattenausfall (wenn extern gelagert) |

Ein Snapshot ist also ein Sicherheitsnetz für Experimente, kein Ersatz für ein
Backup.

## Snapshot

Container 100 → *Snapshots → Take Snapshot*.

| Feld | Wert |
|---|---|
| Name | `nach-grundinstallation` |
| Beschreibung | AdGuard installiert und eingerichtet, vor Änderungen an Filterlisten |

### Rücksprungtest

Ein Snapshot oder Backup, der nie zurückgespielt wurde, ist nur eine Vermutung.
Deshalb habe ich den Rücksprung einmal bewusst getestet:

```bash
touch /root/TESTDATEI     # im Container eine Datei anlegen
# im Panel: Snapshot auswählen -> Rollback
ls /root                  # die Datei muss verschwunden sein
```

Die Datei war nach dem Rollback verschwunden, der Snapshot funktioniert.

## Backup-Job

*Rechenzentrum → Backup → Hinzufügen*

| Einstellung | Wert | Begründung |
|---|---|---|
| Speicherort | `local` | einziger verfügbarer Speicher, siehe Einschränkung unten |
| Zeitplan | täglich 03:00 | außerhalb der Nutzungszeiten |
| Auswahlmodus | Alle | künftige Container und VMs werden automatisch mitgesichert |
| Retention | `keep-last` = 3 | begrenzt den Platzbedarf auf der Systempartition |
| Modus | Snapshot | Gäste laufen während der Sicherung weiter |
| Komprimierung | ZSTD | guter Kompromiss aus Geschwindigkeit und Größe |
| Benachrichtigung | bei Fehlern | per E-Mail |

Den Auswahlmodus *Alle* habe ich bewusst gewählt: Bei einer Auswahl einzelner Gäste
würde ein neu angelegter Container stillschweigend nicht gesichert, bis jemand
daran denkt, ihn nachzutragen.

Den ersten Lauf habe ich manuell über *Jetzt ausführen* angestoßen, um nicht bis
03:00 Uhr auf das Ergebnis warten zu müssen.

> **Bekannte Einschränkung:** Die Sicherungen liegen auf derselben SSD wie die
> Originale. Das schützt gegen Fehlkonfiguration und gelöschte Dateien,
> **nicht** gegen einen Ausfall der SSD. Das ist eine bewusste Zwischenlösung,
> bis ein externes Laufwerk vorhanden ist. Mit der 60 GB großen Gameserver-VM
> wird der Platz auf der Systempartition zudem knapp; der freie Speicher ist zu
> beobachten.

## Offene Punkte

- [ ] externe Festplatte beschaffen, Backup-Ziel umziehen
- [ ] 3-2-1-Regel umsetzen (drei Kopien, zwei Medien, eine außer Haus)
- [ ] Speicherplatz auf `local` überwachen

## Was ich dabei gelernt habe

- Snapshot und Backup sind zwei verschiedene Werkzeuge. Ein Snapshot schützt mich
  vor mir selbst, ein Backup erst dann vor Hardwareausfall, wenn es woanders
  liegt.
- Ein Backup, das nie zurückgespielt wurde, ist nur eine Vermutung. Der
  Rücksprungtest hat fünf Minuten gedauert und gibt echte Sicherheit.
- Bekannte Schwächen schreibe ich offen auf, statt sie zu verschweigen. Die
  Zwischenlösung ist bewusst gewählt und hat ein klares Ablaufdatum: das externe
  Laufwerk.

---

[← 07 – Fernzugriff](07-fernzugriff.md) · [Übersicht](../README.md) · [09 – Gameserver →](09-gameserver.md)
