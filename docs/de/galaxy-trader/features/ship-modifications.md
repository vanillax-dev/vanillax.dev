---
title: "Schiffmodifikationen"
lang: de
original_id: 42
translation_id: 9
original_url: "https://crapcode.dev/de/features/ship-modifications.html"
exported: 2026-10-26
---

Automatische Konsortiums-Rumpf- und Antriebsboni nach Pilotenstufe und Schiffsklasse (seit **v0.15.17**).

## Übersicht

*Seit **v0.15.17**: nur noch Bonus-Mods des Konsortiums. **Straf-Mods** für unterqualifizierte Piloten auf großen Schiffen wurden **entfernt**.*

Wenn in **Globale Einstellungen → Schiffmodifikationen** aktiviert, installiert Galaxy Trader automatisch **Handelskonsortium**-Rumpf- und Antriebsmodifikationen auf GT-Schiffen. Boni hängen von **Pilotenstufe**, **Schiffsklasse** (S/M/L/XL) und abgeschlossener **Konsortiums-Forschung** am Spieler-HQ ab. Kein manuelles Einbauen nötig.

Alle GT-Modifikationen sind nur systemseitig (in der Schiffs-UI als **GT System Only** gekennzeichnet). Beim Abbrechen des Galaxy-Trader-Befehls oder beim Deaktivieren der Funktion werden nur von GT installierte Mods entfernt.

## Ablauf

Das System läuft im Hintergrund. Bei Levelaufstieg, Training, freigeschalteter Konsortiums-Forschung oder geändertem Global-Schalter gleicht GT jedes registrierte Schiff ab und installiert, stuft hoch oder entfernt eigene Mods passend zur gewünschten Stufe.

**Vom Spieler installierte Mods werden nie verändert.** Eigene Rumpf- oder Antriebsmods in einem Slot lässt GT unangetastet. Für eigene Mods auf einem GT-Schiff zuerst den **Galaxy-Trader-Standardbefehl beenden** — GT entfernt nur seine Modifikationen und gibt die Slots frei.

## Handelskonsortium-Forschung (erforderlich)

Bonus-Stufen sind über eine **dreistufige Konsortiums-Forschungskette** am HQ freigeschaltet. Das ist **getrennt von der normalen Vanilla-Schiffsmod-Forschung** im Technologiebaum.

![Mod-Forschung](../../../assets/images/galaxy-trader/mod-research.png)

| Forschung (HQ) | Schaltet frei | Voraussetzung |
|---|---|---|
| **Handelskonsortium: Flottenstandard** | Stufe-1-Rumpf- und Antriebsmods | Keine (erster Schritt) |
| **Handelskonsortium: Sonderspezifikation** | Stufe-2-Rumpf- und Antriebsmods | Flottenstandard |
| **Handelskonsortium: Technologie des verschollenen Konsortiumsschiffs** | Stufe-3-Rumpf- und Antriebsmods | Sonderspezifikation |

### Forschungsmaterialien (HQ)

Jedes Projekt wird am **Spieler-HQ** erforscht. Die Zeiten sind Basisdauer ohne Arbeitskräfte-Boni.

| Forschung | Dauer | Benötigte Materialien |
|---|---|---|
| **Flottenstandard** | 10 Min. | Nividium 100, Fortschrittliche Elektronik 500, Energiezellen 625, Feldspulen 250, Superfluides Kühlmittel 400 |
| **Sonderspezifikation** | 15 Min. | Nividium 400, Fortschrittliche Elektronik 2.000, Energiezellen 2.500, Feldspulen 1.000, Superfluides Kühlmittel 1.600 |
| **Technologie des verschollenen Konsortiumsschiffs** | 20 Min. | Nividium 1.600, Fortschrittliche Elektronik 8.000, Energiezellen 10.000, Feldspulen 4.000, Superfluides Kühlmittel 6.400 |

**Sonderspezifikation** setzt abgeschlossenen **Flottenstandard** voraus; **Verlorene Technologie** setzt **Sonderspezifikation** voraus (zusätzlich zu den Materialkosten).

Qualifiziert sich ein Pilot für eine höhere Stufe, die Forschung aber fehlt noch, installiert GT die **höchste erlaubte Stufe** (z. B. Level-15-XL-Pilot mit nur Flottenstandard behält Stufe 1, bis die weiteren Projekte fertig sind). Nach Forschungsabschluss werden berechtigte Schiffe automatisch aktualisiert.

## Wann Boni greifen (Pilotenstufe + Schiffsklasse)

Schwellen variieren nach Rumpfgröße. Unter der Stufe-1-Schwelle der Klasse gibt es **keinen GT-Bonus** (Serienleistung — keine Strafe).

| Schiffsklasse | Stufe 1 (Flottenstandard) | Stufe 2 (Sonderspezifikation) | Stufe 3 (Verlorene Technologie) |
|---|---|---|---|
| **S** | Stufe 2+ | Stufe 4+ | Stufe 7+ |
| **M** | Stufe 4+ | Stufe 7+ | Stufe 10+ |
| **L** | Stufe 7+ | Stufe 10+ | Stufe 13+ |
| **XL** | Stufe 10+ | Stufe 13+ | Stufe 15 |

## Bonuseffekte (pro Stufe)

Jede Stufe installiert einen Rumpf- und einen Antriebsmod. Rumpfmods senken die Masse und erhöhen die Radarreichweite. Antriebsmods verbessern Vorwärts-Schub, Rotation und Strafe; höhere Stufen addieren Boost-Schub (Stufe 1 ohne Boost-Bonus). Feste Werte — keine Zufallswerte.

| Stufe | Rumpf (Masse / Radar) | Antrieb (Vorwärts / Boost / Rotation / Strafe) |
|---|---|---|
| **1 — Flottenstandard** | -10% / +20% | +10% / — / +20% / +10% |
| **2 — Sonderspezifikation** | -15% / +20% | +20% / +5% bis +25% / +50% / +25% |
| **3 — Verlorene Technologie** | -20% / +20% | +30% / +10% bis +50% / +120% / +60% |

## Eigene Mods auf einem GT-Schiff

Läuft ein Galaxy-Trader-Befehl und GT belegt einen Mod-Slot, können Sie diesen nicht manuell tauschen.

1. **Galaxy-Trader-Standardbefehl beenden oder ersetzen.** GT entfernt **nur seine eigenen** Konsortiums-Mods und gibt diese Slots frei.
2. **Eigene Mods an der Werft einbauen** (oder im normalen Ausrüstungsmenü) in den freigewordenen Slots.
3. **Galaxy Trader später erneut zuweisen**, wenn Sie Konsortiums-Boni in *noch freien* Slots wollen — bei aktivierter Option **Schiffmodifikationen** in den Globalen Einstellungen.

**Ihre selbst eingebauten Mods werden nie überschrieben.** Beim erneuten GT-Lauf installiert oder stuft GT nur in Slots hoch, die es verwaltet. Haben Sie bereits einen eigenen Rumpf- oder Antriebsmod in einem Slot, **überspringt GT diesen Slot** und lässt Ihren Mod unverändert. Spieler-Mods und GT-Konsortiums-Boni können auf demselben Schiff gemischt werden (z. B. eigener Antriebsmod in einem Slot, GT-Rumpfbonus im anderen — wenn beide Slots vorhanden sind).

## Tipps

- Konsortiums-Forschung früh angehen, wenn Sie die Funktion nutzen — Pilotenstufe allein reicht für Stufe 2/3 nicht.
- Große Schiffe brauchen höhere Pilotenstufen für Boni; ein Stufe-5-Pilot auf einem XL-Frachter fliegt ohne GT-Mods (ohne Verlangsamungsstrafe).
- [Pilotenaustausch](pilot-exchange.md) nutzen, um höchste Piloten auf die größten Rümpfe zu setzen.
- Aktive Mods in der Ausrüstungsliste prüfen oder **GT Diagnose** für Zielstufe, Forschungssperren und Installationsstatus.
