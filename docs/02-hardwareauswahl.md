# 02 – Hardwareauswahl

**Kurz gesagt:** Wegen der stark gestiegenen RAM-Preise 2026 habe ich gezielt nach gebrauchter
Business-Hardware gesucht, in der der Speicher bereits verbaut ist. Geworden ist es eine
Lenovo ThinkStation P330 mit i7-9700K und 32 GB RAM für 360 €. Einen kompakten Tiny-PC,
ein US-Angebot und klassische Server-Hardware habe ich mit Begründung verworfen.

## Marktlage im September 2026

Die Auswahl wurde stark von der aktuellen Speicherknappheit geprägt. Durch die
Verlagerung von Fertigungskapazitäten auf HBM für KI-Beschleuniger sind die
DRAM-Preise seit Ende 2025 massiv gestiegen, und zwar auch bei DDR4, weil die
Hersteller dort die Produktion zurückgefahren haben. 32-GB-DDR4-Kits kosteten im
Herbst 2025 noch deutlich unter 100 €, Anfang 2026 bereits ein Vielfaches davon.
Eine Entspannung wird von Analysten frühestens für 2027 erwartet.

**Konsequenz für die Auswahl:** Ein Neubau mit aktueller Plattform war im Budget
nicht sinnvoll darstellbar. Stattdessen habe ich gezielt nach gebrauchter
Business-Hardware gesucht, bei der der Arbeitsspeicher bereits verbaut ist, weil
das günstiger ist als der Einzelkauf der Module.

## Auswahlkriterien

| Kriterium | Anforderung | Begründung |
|---|---|---|
| CPU | hohe Single-Core-Leistung, kein „T"-Modell | Minecraft und Project Zomboid profitieren primär vom Takt; T-Modelle sind auf 35 W gedrosselt |
| iGPU | Intel mit Quick Sync | effizientes Hardware-Transkodieren für Jellyfin ohne separate Grafikkarte |
| RAM | mind. 16 GB verbaut, 4 Slots | Aufrüstbarkeit ohne Austausch vorhandener Module |
| Bauform | SFF oder Tower | Platz für 3,5"-Festplatten, bessere Kühlung, leiser |
| Händler | gewerblich, in Deutschland | Gewährleistung, Widerrufsrecht, kein Zoll |

## Geprüfte und verworfene Alternativen

### Lenovo ThinkStation P340 Tiny – 624 €

Verworfen. Der Preis lag deutlich über Budget, ohne dass Speicher und Backup
enthalten gewesen wären. Entscheidender war die Bauform: Im Tiny-Gehäuse ist
kein Platz für eine 3,5"-Festplatte, und es stehen nur zwei SO-DIMM-Slots zur
Verfügung, was das spätere Aufrüsten erschwert. Die verbaute CPU (i7-10700T)
ist auf 35 W begrenzt und hält unter Dauerlast im kompakten Gehäuse den
Turbotakt nicht.

### Lenovo ThinkStation P330 SFF (US-Angebot) – 199,99 USD

Verworfen. Die Hardware passte, das Angebot stammte jedoch von einem
US-Verkäufer. Zusätzlich zum Warenwert wären Versand, 19 % Einfuhrumsatzsteuer
und ggf. Bearbeitungsgebühren angefallen, sodass der reale Endpreis bei
geschätzt 250–300 € gelegen hätte. Zudem wäre eine Reklamation mit
internationalem Rückversand aufwendig geworden.

### HPE ProLiant ML10 und vergleichbare Server-Systeme

Aus dem Bekanntenkreis wurde mir echte Server-Hardware empfohlen. Ich habe mich
nach Abwägung dagegen entschieden:

- **ECC-RAM** ist teurer und in der aktuellen Marktlage besonders knapp; für ein
  Homelab ohne Verfügbarkeitsanspruch kein notwendiges Merkmal
- **keine nutzbare iGPU**, damit kein Quick Sync für Jellyfin; eine separate
  Grafikkarte würde Anschaffungskosten und Stromverbrauch erhöhen
- **Leerlaufverbrauch** von Tower-Servern liegt typischerweise bei 50–80 W
  statt 20–35 W, bei 24/7-Betrieb ein relevanter Kostenfaktor
- **Lautstärke** im Wohnbereich problematisch
- verfügbare Modelle mit passendem Preis haben schwache CPUs (Xeon E3 älterer
  Generation), die der Anforderung an Single-Core-Leistung nicht genügen

Sinnvolle Alternative für später: ein ausgemusterter Rack-Server als reine
Lab-Maschine, die nur bei Bedarf eingeschaltet wird, um iLO/iDRAC,
RAID-Controller und Rack-Technik kennenzulernen, ohne den produktiven Server zu
belasten.

## Gewähltes System

**Lenovo ThinkStation P330 Gen2 (Tower)**, gekauft am 22.09.2026 über einen
gewerblichen Händler auf eBay.de für 360 € inkl. MwSt.

![Innenansicht der ThinkStation P330](../assets/screenshots/hardware-innenansicht.jpg)

*Innenansicht nach dem Öffnen: oben links CPU-Kühler und RAM-Bereich, unten das
400-W-Netzteil, rechts die Laufwerksschächte für spätere Festplatten.
Seriennummern und MAC-Adresse sind geschwärzt.*

| Komponente | Spezifikation |
|---|---|
| CPU | Intel Core i7-9700K, 8 Kerne / 8 Threads, bis 4,9 GHz Turbo |
| RAM | 32 GB DDR4-2666 (2 × 16 GB, Samsung M378A2K43DB1-CTD, dual rank) |
| Mainboard | Lenovo I3X0RMS, 4 DIMM-Slots, max. 64 GB |
| SSD | 512 GB M.2 NVMe |
| iGPU | Intel UHD Graphics 630 (Quick Sync) |
| Netzteil | FSP 400 W, 80 PLUS |

Vor dem Kauf habe ich mir vom Händler bestätigen lassen, dass die 32 GB als **2 × 16 GB**
verbaut sind (zwei Slots bleiben frei) und es sich tatsächlich um die
K-Variante der CPU handelt.

### Warum diese Konfiguration passt

Der wesentliche Vorteil ist der bereits verbaute Speicher. 32 GB separat zu
kaufen hätte in der aktuellen Marktlage einen erheblichen Teil des Budgets
gebunden. Der i7-9700K bietet die höchste Single-Core-Leistung aller geprüften
Optionen. Das Tower-Gehäuse bietet Platz für spätere Festplatten und kühlt
besser als kompakte Bauformen. Die integrierte UHD 630 deckt die
Transkodierungsanforderung ohne zusätzliche Grafikkarte ab.

Bewusst verzichtet habe ich auf ECC-Speicher und Fernwartung (iLO/iDRAC). Beides
sind Merkmale, von denen keine der formulierten Anforderungen profitiert.

## Restbudget

| Position | Betrag |
|---|---|
| Budget gesamt | ca. 500 € |
| ThinkStation P330 | 360 € |
| **verbleibend** | **ca. 140 €** |

Vorgesehen für: Festplatte für Mediendaten, externes Laufwerk für Backups.

## Betriebskosten

Überschlag auf Basis eines geschätzten Tagesdurchschnitts von ca. 40 W:

| Betriebszustand | geschätzte Leistungsaufnahme |
|---|---|
| Leerlauf (nur AdGuard) | 25–35 W |
| Streaming über Quick Sync | 40–50 W |
| aktiver Gameserver | 60–90 W |
| Volllast (praktisch nie) | 120 W+ |

Bei ca. 350 kWh/Jahr und einem angenommenen Strompreis von 35 ct/kWh ergeben
sich etwa **120 € pro Jahr**. Faustregel für künftige Entscheidungen: 1 W
Dauerverbrauch entspricht rund 3 € im Jahr.

Geplante Optimierungen: C-States im BIOS aktivieren, CPU-Governor auf
`powersave` oder `schedutil`, nicht benötigte Komponenten (WLAN, Audio) im BIOS
deaktivieren, Spindown für Datenfestplatten. Zur Verifikation ist die Messung
mit einem Steckdosenmessgerät vorgesehen (Vorher-/Nachher-Vergleich).

## Was ich dabei gelernt habe

- Beim Vergleich zählt der Endpreis, nicht der Angebotspreis. Beim US-Angebot
  hätten Versand, Einfuhrumsatzsteuer und ein umständlicher Reklamationsweg den
  scheinbaren Preisvorteil aufgefressen.
- „Server-Hardware" ist für ein Homelab nicht automatisch die bessere Wahl.
  Stromverbrauch, Lautstärke und eine iGPU mit Quick Sync waren für meine
  Anforderungen wichtiger als ECC oder Fernwartung.
- Faustregel für künftige Entscheidungen: 1 W Dauerverbrauch kostet rund 3 € im
  Jahr.

---

[← 01 – Zielsetzung](01-zielsetzung.md) · [Übersicht](../README.md) · [03 – Eingangstest →](03-eingangstest.md)
