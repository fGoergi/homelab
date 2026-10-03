# 03 – Eingangstest und Speicherdefekt

**Kurz gesagt:** Gebrauchte Hardware habe ich vor der Inbetriebnahme gründlich geprüft, und das hat
sich sofort ausgezahlt: Eines der beiden RAM-Module hatte einen reproduzierbaren Bitfehler.
In vier MemTest86-Durchläufen habe ich den Fehler Schritt für Schritt auf ein einzelnes
Modul eingegrenzt und dieses anhand der Seriennummer reklamiert.

## Warum ein Eingangstest

Bei gebrauchter Hardware ist die Zeit innerhalb der 14-tägigen Widerrufsfrist
das Fenster, in dem sich Probleme ohne Diskussion klären lassen. Besonders
kritisch sind Speicherfehler: Sie äußern sich nicht als klarer Ausfall, sondern
als sporadische Abstürze, fehlerhafte Backups oder stille Datenkorruption. Die
Ursache wird dann häufig wochenlang in der Software gesucht.

Vor der eigentlichen Inbetriebnahme habe ich deshalb geprüft:

1. Entspricht die Ausstattung der Artikelbeschreibung?
2. Läuft der Arbeitsspeicher fehlerfrei?
3. Bleiben die Temperaturen unter Last im zulässigen Bereich?

## Schritt 1 – Ausstattung prüfen

Das Gerät wurde mit vorinstalliertem Windows 11 geliefert. Vor dem Überschreiben
habe ich es genutzt, um die Ausstattung zu verifizieren (Task-Manager, Reiter
*Leistung*):

| Merkmal | erwartet | vorgefunden |
|---|---|---|
| CPU | Intel Core i7-9700K | bestätigt |
| RAM | 32 GB | bestätigt |
| Slot-Belegung | 2 von 4 | bestätigt |
| SSD | 512 GB | bestätigt |

**Hinweis zum Auslesen des Windows-Keys:** Der häufig zitierte Befehl über
`wmic` funktioniert nicht mehr, da das Werkzeug in aktuellen
Windows-11-Versionen entfernt wurde. Der aktuelle Weg ist PowerShell als
Administrator:

```powershell
(Get-CimInstance -ClassName SoftwareLicensingService).OA3xOriginalProductKey
```

Bleibt die Ausgabe leer, ist kein OEM-Key im UEFI hinterlegt. Für dieses
Projekt ohne Bedeutung, da Windows durch Proxmox ersetzt wird.

## Schritt 2 – Speichertest mit MemTest86

Verwendet wurde MemTest86 V11.7 Free (PassMark), gestartet von einem
UEFI-Boot-Stick.

### Durchlauf 1 – Ausgangszustand

| | |
|---|---|
| Datum | 25.09.2026, 20:04 Uhr |
| Dauer | 3:30:47 |
| Konfiguration | beide Module, Dual Channel, 2666 MT/s (19-19-19-43) |
| Ergebnis | **FAIL – 12 Fehler** |
| Tests bestanden | 41 von 48 |
| Fehleradresse | 0x106E32E28 (4206 MB), niedrigste = höchste |
| Bits in Error | 1 (Maske 0x800000, entspricht Bit 23) |
| betroffene Tests | 5, 7 und 8 |
| CPU-Temperatur | min 53 °C / max 80 °C / Ø 71 °C |

Beispielzeile aus dem Protokoll:

```
[MEM ERROR - Data] Test: 5, CPU: 6, Address: 106E32E28, Expected: 6042F5C3, Actual: 60C2F5C3
```

Die Abweichung zwischen erwartetem und tatsächlichem Wert beträgt in **jeder**
Fehlerzeile exakt 0x80000, also immer dasselbe Bit. Zusammen mit der stets
identischen Adresse ist das das typische Bild einer defekten Speicherzelle und
kein sporadischer Effekt.

### Durchlauf 2 – nach erneutem Einsetzen der Module

Mein erster Verdacht waren Kontaktprobleme durch den Transport. Ich habe beide
Module entnommen, die Kontakte kontrolliert und die Module in dieselben Slots
zurückgesetzt.

| | |
|---|---|
| Datum | 26.09.2026, 06:10 Uhr |
| Ergebnis | **FAIL – 5 Fehler** |
| Fehleradresse | 0x106E32E28 (unverändert) |

Damit war ein Kontaktproblem ausgeschlossen.

### Durchlauf 3 – Modul A einzeln

Zur Eingrenzung habe ich jeweils nur ein Modul im **selben** Slot betrieben, damit
Modul und Steckplatz als Fehlerquelle unterscheidbar bleiben. Zur Verkürzung
wurden nur die zuvor auffälligen Tests 5, 7 und 8 ausgeführt.

| | |
|---|---|
| Datum | 26.09.2026, 07:20 Uhr |
| Ergebnis | **FAIL – 5 Fehler** |
| Fehleradresse | 0x83719728 (2103 MB) |

Bemerkenswert: Die Adresse entspricht genau der Hälfte der Adresse aus dem
Dual-Channel-Betrieb. Das ist plausibel, da im Dual-Channel-Betrieb die Daten
abwechselnd auf beide Module verteilt werden und dieselbe physische Zelle
dadurch unter der doppelten logischen Adresse erscheint. Die Beobachtung
bestätigt, dass in beiden Konfigurationen dieselbe physische Zelle betroffen
ist.

### Durchlauf 4 – Modul B einzeln

| | |
|---|---|
| Datum | 26.09.2026, 08:01 Uhr |
| Dauer | 8:48 |
| Ergebnis | **PASS – 0 Fehler** |
| Tests bestanden | 3 von 3 |

## Ergebnis der Diagnose

| Modul | Seriennummer (SPD) | Ergebnis |
|---|---|---|
| Modul A | *im Protokoll als `MODUL-A`* | **defekt** – reproduzierbarer Bitfehler |
| Modul B | *im Protokoll als `MODUL-B`* | fehlerfrei |

Da Modul B im selben Steckplatz fehlerfrei läuft, sind Mainboard und
Speichercontroller als Ursache ausgeschlossen. Der Defekt liegt eindeutig im
Modul.

Die Seriennummern stehen nicht auf dem Bildschirm, sondern nur in den
Protokolldateien, die MemTest86 auf den Boot-Stick schreibt. Sie sind für die
Reklamation der entscheidende Nachweis, weil sie das betroffene Modul eindeutig
benennen.

Die [Protokolle](../assets/memtest/) liegen im Repository. Darin habe ich die
Seriennummern der Module durch `MODUL-A` und `MODUL-B` ersetzt und die
Seriennummer des Geräts sowie die MAC-Adresse geschwärzt; die vollständigen
Originale habe ich dem Händler geschickt.

## Reklamation

Ich habe den Händler mit allen vier Protokollen im Anhang kontaktiert. Inhalt
der Meldung:

- Modul A zeigt reproduzierbar Bitfehler an fester Adresse und
  fester Bitposition
- Fehler tritt über mehrere Durchläufe und nach erneutem Einsetzen auf
- Modul B ist im Einzeltest fehlerfrei, ein Mainboard-Defekt ist
  damit ausgeschlossen
- Bitte um Austausch des defekten Moduls

Der Händler hat den Austausch zugesagt. Bis zum Eintreffen des Ersatzes lief der
Server mit dem intakten 16-GB-Modul weiter, was für die ersten Dienste
ausreichte.

**Nachtrag (Oktober 2026):** Das Ersatzmodul ist eingebaut, Proxmox meldet
wieder rund 32 GB Arbeitsspeicher.

## Offene Punkte

- **Wärmeleitpaste erneuern.** Die CPU erreichte unter MemTest86 maximal 80 °C
  bei einem Durchschnitt von 71–74 °C. Das ist unkritisch, für eine nicht voll
  auslastende Speicherprüfung aber eher hoch. Bei einem Gerät dieses Alters ist
  eine Reinigung des Kühlers und neue Wärmeleitpaste sinnvoll.
- **Nachtest nach Erhalt des Ersatzmoduls.** Vor der produktiven Nutzung erneut
  ein vollständiger MemTest86-Durchlauf mit beiden Modulen.

## Was ich dabei gelernt habe

Der Test hat sich unmittelbar gelohnt. Ohne ihn wäre mir der Fehler erst im
Betrieb aufgefallen, vermutlich als scheinbar zufällige Abstürze einzelner
virtueller Maschinen, und ich hätte an der falschen Stelle gesucht.

Methodisch nehme ich vor allem die Reihenfolge mit: erst das Einfache
ausschließen (Kontaktproblem), dann systematisch eingrenzen (Module einzeln,
gleicher Slot) und dabei immer nur eine Variable ändern. Außerdem enthalten die
Protokolldateien deutlich mehr Information als die Bildschirmanzeige. Erst die
Seriennummern daraus haben eine eindeutige Reklamation möglich gemacht.

---

[← 02 – Hardwareauswahl](02-hardwareauswahl.md) · [Übersicht](../README.md) · [04 – Proxmox-Installation →](04-proxmox-installation.md)
