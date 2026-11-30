---
title: "Vollständige Einstellungsreferenz"
lang: de
original_id: 39
translation_id: 26
original_url: "https://crapcode.dev/de/complete-settings-reference.html"
exported: 2026-10-26
---

Schnellreferenz-Tabelle für alle Galaxy Trader-Einstellungen. Für ausführliche Erklärungen siehe [Globale Einstellungen](management/global-settings.md) und [Schiffsbefehls-Einstellungen](getting-started/ship-order-settings/index.md).

## Pro-Schiff-Einstellungen (Galaxy Trader MK3)

| Einstellung | Standard | Bereich |
|---|---|---|
| Heimatbasis | Aktueller Sektor | Sektor oder Station |
| Max Kauf-Distanz | Fertigkeitsbasiert | 0–25 Sprünge |
| Max Verkaufs-Distanz | Fertigkeitsbasiert | 0–25 Sprünge |
| Illegale Waren erlauben | Aus | An/Aus |
| Illegaler Routenfilter (0.11.3) | Aus | An/Aus |
| Träger/Aux-Schiffe ignorieren | Aus | An/Aus |
| Bau-Lager ignorieren | Aus | An/Aus |
| Handelsregeln ignorieren | Aus | An/Aus |
| MK1-versorgte Stationen ignorieren | An | An/Aus |
| Spielerpreise ignorieren | Aus | An/Aus |
| Logbucheinträge | An | An/Aus |
| Spielerstationen priorisieren | Aus | An/Aus |
| Auto-Waren | An | An/Aus |
| Warenkorb | Leer | Warenliste |
| Prioritäts-Waren | Leer | Warenliste |
| Prioritäts-Score % | 150% | 125–300% |
| Sektor-Whitelist | Leer | Sektorliste |
| Distanz-Strafe | 50% | 0–100% |
| Benachrichtigungsstufe | 1 | 0–2 |
| Ladefüllungsziel | 0% (aus) | 0–100% |

## Pro-Schiff-Einstellungen (Galaxy Trader MK4 Versorgung)

*Seit v0.15.0.* Stationsversorgung vom Markt (MK4-Cache + Live-Suche). **Prioritätsregler** für Lieferziele und Lieferanten (0–10; 0 = aus) ersetzen die Legacy-An/Aus-Schalter. Siehe [MK4 Versorgung](getting-started/ship-order-settings/mk4-supply-trader.md).

| Einstellung | Standard | Bereich |
|---|---|---|
| Heimat | Aktueller Sektor | Sektor oder Station |
| Zur Heimatstation zuweisen | An | An/Aus |
| Abdeckungsentfernung | Fähigkeitsbasiert | 1–25 Sprünge |
| Kauf-Distanz (Einkauf) | Fähigkeitsbasiert | 1–25 Sprünge |
| Nur Heimat beliefern | Aus | An/Aus |
| Spieler-Lieferantenpriorität | 5 | 0–10 |
| Fraktions-Lieferantenpriorität | 5 | 0–10 |
| Build-Speicher-Priorität | 10 | 0–10 |
| Stations-Priorität | 8 | 0–10 |
| Hilfsschiff-Priorität | 0 | 0–10 |
| Träger-Priorität | 0 | 0–10 |
| Ressourcen / Zwischenprodukte / Handelswaren | Je An | An/Aus |
| Auto-Waren | An | An/Aus |
| Warenkorb | Leer | Warenliste |
| Prioritäts-Waren | Leer | Warenliste |
| Prioritätswaren-Bonus | 1 | 1–10 |
| Max. Trades pro Zyklus | 3 | 1–3 |
| Rückwärts-Toleranz | 1 | 0–5 |
| Min. Frachtnutzung % | 80 | 10–100 |
| Kleine Zielauffüllungen erlauben | An | An/Aus |
| Min. Stationsspeicher % | 100 (aus) | 5–100 |
| Stations-Freigabeliste | Leer | Stationsliste |
| Stations-Sperrliste | Leer | Stationsliste |
| Illegale Waren erlauben | Aus | An/Aus |
| Illegaler Routenfilter | Aus | An/Aus |
| Leerlauf-Parken | Aus | An/Aus |
| Autoskalierung | Aus | An/Aus |
| Handelsregeln ignorieren | Aus | An/Aus |
| MK1-versorgte Stationen ignorieren | An | An/Aus |
| Logbucheinträge | An | An/Aus |
| Sektor-Whitelist | Leer | Sektorliste |
| Distanz-Strafe | 50% | 0–100% |

## Pro-Schiff-Einstellungen (Galaxy Trader MK2 — Verteilungshändler)

| Einstellung | Standard | Bereich | Beschreibung |
|---|---|---|---|
| Heimatstation | Keine | Station | Anker-/Kontextstation. |
| Heimatsektor | Keiner | Sektor | Optional für Leerlauf-Parken. |
| Zielliste | Leer | Stationsliste | Lieferziele. Erforderlich bei leerer Quellenliste (Auto-Source, ab v0.15.14). |
| Quellenliste | Leer | Stationsliste | Quellen. Leer = Auto-Source (Marktkauf). |
| Min Lager % | 20 | 0–98 | „Braucht Hilfe“ für die Station, die beliefert wird. Bidirektional an: gilt auch für Quellenlisten-Stationen, wenn sie beliefert werden. Siehe MK2-Artikel. |
| Statisches Lager % | 40 | 0–99 | Abgabe-Schwelle — die abgebende Station muss darüber liegen. |
| Max Lager % | 70 | 0–100 | Überschuss-Schwelle — darüber auch Belieferung ohne dringenden Bedarf. |
| Bidirektionaler Modus | Aus | An/Aus | Prüft Quelle→Ziel und Ziel→Quelle. Aus = nur Quelle→Ziel. |
| Angebotseinstellungen ignorieren | Aus | An/Aus | Interne Ware-Exchange-Transfers zwischen Stationen. |
| Auto-Waren | An | An/Aus |  |
| Warenkorb | Leer | Warenliste |  |
| Max Distanz | Fertigkeitsbasiert | 0–25 Sprünge | Reichweite; Auto-Source-Suchradius. |
| Lieferanten-Preisobergrenze | 90 | 0–200 | NPC-Preisobergrenze (Auto-Source und NPC-Quellen; ab v0.15.14). 100 = Galaxiedurchschnitt; 90 = bis 10 % darüber (Standard). Niedriger = großzügiger; höher = strenger. |
| Illegale Waren erlauben | Aus | An/Aus |  |
| Illegale-Route-Filter | Aus | An/Aus |  |
| Leerlauf-Parken | Aus | An/Aus |  |
| Autoskalierung | Aus | An/Aus |  |
| Handelsregeln ignorieren | Aus | An/Aus |  |
| Niedrige Mengen erlauben | Aus | An/Aus |  |
| Niedrige Mengen-Untergrenze % | 10 | 1–50 |  |
| Logbucheinträge | An | An/Aus | Seit v0.17.5. Assist-Untergebene erben die Einstellung. |
| Flottenkoordination | An | An/Aus |  |
| Benachrichtigungsstufe | 1 | 0–2 |  |

## Pro-Schiff-Einstellungen (Galaxy Trader MK1 — Stationshändler)

| Einstellung | Standard | Bereich |
|---|---|---|
| Heimatstation | Keine (erforderlich) | Spielerstation |
| Max Verkaufs-Distanz | Fertigkeitsbasiert | 0–25 Sprünge |
| Station versorgen | Aus | An/Aus |
| Min Stations-Lager % | 50% | 10–90% |
| Illegale Waren erlauben | Aus | An/Aus |
| Handelsregeln ignorieren | Aus | An/Aus |
| Warenfilter | Leer (auto) | Warenliste |
| Verkaufs-Ladefüllungsziel | 90% | 50–100% |
| Fracht / Gewinn | Gewinn (2) | 1–2 |
| Kauf-Ladefüllungsziel | 80% | 50–100% |
| Rückkehr nach Hause zwischen den Zyklen | Aus | An/Aus |
| Mehrfachhandel zulassen | An | An/Aus |
| Rückwärts-Toleranz | 1 | 0–5 |
| Logbucheinträge | An | An/Aus |
| Benachrichtigungsstufe | 1 | 0–2 |

## Globale Einstellungen: EP und Training

| Einstellung | Standard | Bereich |
|---|---|---|
| Nur Vanilla-EP (Menü: „Verwenden Sie nur Vanilla XP“) | Aus | An/Aus |
| Automatisches Training | An | An/Aus |
| EP-Multiplikator | 100% | 50–200% |
| Kommandanten-Bonus-Prozent | 10% | 0–50% |

*Automatisches Training, EP-Multiplikator und Kommandanten-Bonus erscheinen nur, wenn „Nur Vanilla-EP“ aus ist.*

## Globale Einstellungen: Handels-Preisbereiche

| Einstellung | Standard | Bereich |
|---|---|---|
| Gewinnschwelle Basis | 100 Cr | 0–500 Cr |
| Min Spielergeld | 1.000 Cr | 1.000–100.000 Cr |
| Verkaufs-Angebotspreis Max | +20% | -100% bis +100% |
| Kauf-Angebotspreis Min | -20% | -100% bis +100% |
| Isoliert: Verkaufspreis Max | +100% | -100% bis +100% |
| Isoliert: Kaufpreis Min | -100% | -100% bis +100% |
| Fallback: Verkaufspreis Max | +50% | -100% bis +100% |
| Fallback: Kaufpreis Min | -50% | -100% bis +100% |

## Globale Einstellungen: Flottenkoordination

| Einstellung | Standard | Bereich |
|---|---|---|
| Flottenkoordination aktivieren | An | An/Aus |
| Cache-Abgabetoleranz | 15% | 0–50% |

## Globale Einstellungen: Bedrohungsvermeidung

| Einstellung | Standard | Bereich |
|---|---|---|
| Bedrohungsvermeidung aktivieren | Aus | An/Aus |
| Feindliche Beziehungs-Schwelle | -20% | -100% bis 0% |
| Dynamische Blacklist nutzen | Aus | An/Aus |
| Feindliche Fraktions-Sektoren blockieren | An | An/Aus |
| Blacklist-Bedrohungsstufe | 3 | 1–5 |
| Max. Blacklist-Umweg | 2 | 0–20 |
| Blacklist neu erstellen | — | Schaltfläche |
| GT-Schiffen zuweisen | — | Schaltfläche |

## Globale Einstellungen: Auto-Reparatur

| Einstellung | Standard | Bereich |
|---|---|---|
| Auto-Reparatur aktivieren | An | An/Aus |
| Rumpf-Reparatur-Schwelle | 95% | 50–99% |

## Globale Einstellungen: Benachrichtigungen

| Einstellung | Standard | Bereich |
|---|---|---|
| Level-Up Popup-Benachrichtigungen | An | An/Aus |
| Einfache Berichtsfrequenz | 1 Min | 0–30 Min |
| Umfassende Berichtsfrequenz | 30 Min | 0–60 Min |

## Globale Einstellungen: Schiffmodifikationen

| Einstellung | Standard | Bereich |
|---|---|---|
| Schiffmodifikationen aktivieren | Aus | An/Aus |

*Nur Konsortiums-Bonus-Mods (seit v0.15.17). Pro Stufe Handelskonsortiums-Forschung am HQ nötig. Vom Spieler installierte Mods werden nie verändert — siehe [Schiffmodifikationen](features/ship-modifications.md).*

## Globale Einstellungen: Defensive Ausrüstung (Level 15)

| Einstellung | Standard | Bereich |
|---|---|---|
| Auto-Auffüllung aktivieren | An | An/Aus |
| Gegenmaßnahmen auffüllen | An | An/Aus |
| Verteidigungsdrohnen auffüllen | An | An/Aus |
| Handelsdrohnen auffüllen | An | An/Aus |
| Lasertürme auffüllen | An | An/Aus |
| Reparaturdrohnen auffüllen | An | An/Aus |
| Gegenmaßnahmen-Schwelle | 50% | 10–100% |
| Vereinheitlichte Kapazitäts-Schwelle | 70% | 10–100% |
| Ausrüstungs-Balance-Profil | Handelsorientiert | 5 Profile |

## Globale Einstellungen: Schiffsbenennung

| Einstellung | Standard | Bereich |
|---|---|---|
| Schiffsumbenennung aktivieren | Aus | An/Aus |
| EP anzeigen | An (Suffix) | An/Aus + Position |
| Rang anzeigen | An (Suffix) | An/Aus + Position |
| Level anzeigen | An (Suffix) | An/Aus + Position |
| Schiffsklasse anzeigen | Aus (Suffix) | An/Aus + Position |
| Status anzeigen | An (Präfix) | An/Aus + Position |
| Standard-Namenquelle | Modellname | 4 Optionen |
| Eigener Blacklist-Tag | CB | Präfix für MK3-Schiffe mit Fraktions-Blacklist |

## Globale Einstellungen: Performance

| Einstellung | Standard | Bereich |
|---|---|---|
| Max gleichzeitige Live-Suchen | 1 | 1–10 |
| Max gleichzeitige Fallback-Suchen | 1 | 1–10 |
| Max zurückgegebene Trades | 20 | 1–100 |
| Max Angebote pro Ware | 20 | 5–100 |
| Max Trades pro Ware | 20 | 5–100 |
| Max Angebote pro Ware für Matching | 20 | 5–100 |
| Early-Exit-Schwelle | 2.000 | 100–10.000 |
| Such-Sperrung TTL | 600s | 60–7.200s |
| Live-Offer-Anhänge-Chunk-Größe | 200 | 50–2.000 |
| Batch-Chunk-Größe | 5 | 5–20 |
| Trade-Gefunden-Signal-Verzögerung | 10 ms | 0–1.000 ms |
| Cache-Abfrage-Chunk-Größe | 10 | — |
| Cache-Abfrage Max-Einträge | 50 | — |

## Globale Einstellungen: Zahlenformat

| Einstellung | Standard | Bereich |
|---|---|---|
| Format-Stil | Deutsch | Deutsch / Englisch |
| M-Suffix nutzen | An | An/Aus |
| M-Suffix-Schwelle | 999.999 | 1.000–999.999.999 |
