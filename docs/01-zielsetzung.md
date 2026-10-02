# 01 – Zielsetzung und Anforderungen

## Motivation

Das Projekt verfolgt zwei Ziele gleichzeitig. Zum einen soll es fachlich etwas
bringen: Virtualisierung, Linux-Administration, Netzwerkgrundlagen und der
Betrieb von Diensten über längere Zeit sind Themen, die sich schlecht nur aus
Vorlesungen lernen lassen. Zum anderen soll am Ende etwas stehen, das
tatsächlich genutzt wird, damit der Server nicht nach zwei Wochen ungenutzt in
der Ecke steht.

## Funktionale Anforderungen

**Werbefilterung im gesamten Heimnetz.** Ein DNS-basierter Filter (AdGuard Home
oder Pi-hole), der für alle Geräte im Netz gilt, ohne dass auf jedem Gerät
etwas installiert werden muss.

**Medienstreaming.** Eigene Medien sollen im Heimnetz auf verschiedenen Geräten
abspielbar sein. Umsetzung über Jellyfin, weil kostenlos und quelloffen.

**Gameserver.** Server für Minecraft, Project Zomboid und Valheim für einen
festen Kreis von etwa vier Spielern. Wichtige Einschränkung, die die
Hardwareanforderungen deutlich senkt: Es wird immer nur ein Spiel gleichzeitig
gespielt, die übrigen Server dürfen gestoppt sein.

**Lernumgebung.** Freie Kapazität für virtuelle Maschinen, in denen ohne Risiko
für die produktiven Dienste experimentiert werden kann.

## Nichtfunktionale Anforderungen

| Anforderung | Begründung |
|---|---|
| Dauerbetrieb 24/7 | DNS-Filter und Spielserver müssen jederzeit erreichbar sein |
| niedriger Stromverbrauch | Betrieb im Wohnbereich, Stromkosten trägt der Haushalt |
| geringe Geräuschentwicklung | Aufstellung nicht in einem separaten Raum |
| Budget ca. 500 € | studentisches Budget, inklusive Speicher und Backup-Medium |
| Erweiterbarkeit | RAM und Speicher sollen später nachrüstbar sein |

## Architekturentscheidung: Hypervisor statt einzelnem Betriebssystem

Alle Dienste direkt auf einem Betriebssystem zu installieren wäre einfacher,
hat aber mehrere Nachteile: Abhängigkeitskonflikte zwischen Diensten, kein
sauberes Zurücksetzen bei Fehlkonfiguration und kein isolierter Spielbereich
zum Lernen.

Gewählt wurde deshalb **Proxmox VE** als Hypervisor. Jeder Dienst läuft in einem
eigenen LXC-Container oder einer eigenen VM. Vorteile:

- Fehler in einem Dienst betreffen die anderen nicht
- Snapshots erlauben gefahrloses Ausprobieren
- Backups pro Container statt pauschal für das ganze System
- Ressourcenzuweisung (RAM, CPU) pro Dienst steuerbar
- LXC-Container sind deutlich sparsamer als vollwertige VMs

Für die Gameserver ist zusätzlich vorgesehen, **nicht** pro Spiel eine eigene VM
anzulegen. Der Arbeitsspeicher einer laufenden VM ist weitgehend belegt, auch
wenn der Dienst darin gerade ungenutzt ist. Stattdessen soll eine gemeinsame VM
mit einem Verwaltungspanel (Pterodactyl/Pelican oder vergleichbar) genutzt
werden, in der einzelne Spielserver bei Bedarf gestartet und gestoppt werden.

## Abgeleiteter Ressourcenbedarf

Überschlagsrechnung für den laufenden Betrieb:

| Komponente | RAM |
|---|---|
| Proxmox VE (Host) | 1–2 GB |
| AdGuard Home | ca. 0,5 GB |
| Jellyfin | ca. 2 GB |
| Gameserver-VM (ein aktiver Server) | ca. 8 GB |
| Lern-VM | 2–4 GB |
| **Summe** | **ca. 14–16 GB** |

Daraus folgt: 16 GB sind der funktionsfähige Einstieg, 32 GB bieten
komfortablen Spielraum. Entscheidend für die CPU-Auswahl ist die
Single-Core-Leistung, da insbesondere Minecraft die Weltsimulation im
Wesentlichen auf einem Kern ausführt.
