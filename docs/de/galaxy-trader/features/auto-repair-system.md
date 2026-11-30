---
title: "Auto-Reparatur-System"
lang: de
original_id: 51
translation_id: 14
original_url: "https://crapcode.dev/de/features/auto-repair-system.html"
exported: 2026-10-15
---

Automatische Reparatur

## Übersicht

Piloten ab Level 12 schicken ihre Schiffe automatisch zur Reparatur, wenn der Rumpfschaden eine einstellbare Schwelle überschreitet.

## Ablauf

Nach jedem Handel prüft das System die Rumpfintegrität. Unter der Schwelle (Standard 95%):

1. Nächste repair-fähige Station finden (Werft, Wharf, Ausrüstungsdock) — spielereigene bevorzugt
2. Dorthin fliegen und andocken
3. Reparatur (Credits werden abgezogen)
4. Zurück zum Handel

Bei aktivierter Schiffsbenennung erscheint der Reparaturstatus im Schiffsnamen.

## Voraussetzungen

- **Pilot Level 12+**
- **Auto-Reparatur** in Globalen Einstellungen aktiv (Standard: An)
- Erreichbare Reparaturstation in Reichweite
- Ausreichend Credits

## Einstellungen

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Auto-Reparatur aktivieren | An | An/Aus | Hauptschalter |
| Rumpf-Reparatur-Schwelle | 95% | 50–99% | Ab diesem Rumpf-% wird repariert |

## Wann Reparatur ausgelöst wird

Prüfung nach jedem abgeschlossenen Handel. Das Schiff unterbricht keinen laufenden Trade.

## Wechselwirkung

**Defensive Ausrüstung:** Gegenmaßnahmen reduzieren Häufigkeit von Rumpfschaden. **Bedrohungserkennung:** Hilft, Kampfsituationen zu vermeiden. **Schiffsbenennung:** Status „RP“ im Namen.

## Tipps

95% Schwelle = auch kleine Kratzer werden repariert. Bei 80–85% handeln Schiffe trotz leichtem Schaden weiter. Reparaturkosten wie Trainingsgebühren vom Hauptkonto.
