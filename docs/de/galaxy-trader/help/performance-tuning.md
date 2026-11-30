---
title: "Performance-Optimierung"
lang: de
original_id: 34
translation_id: 23
original_url: "https://crapcode.dev/de/help/performance-tuning.html"
exported: 2026-10-15
---

## Wann notwendig?

Für die meisten Spieler mit wenigen Händlern reichen die Standardeinstellungen. Diese Seite wird relevant bei größeren Flotten (ca. 30+ Schiffe) oder Rucklern bei der Handelssuche.

## Suchsystem verstehen

Live-Suchen scannen die Galaxie in Echtzeit – gründlich, aber aufwendig. Cache-Suchen nutzen bereits gefundene Trades – schnell und leicht. Fallback-Suchen laufen, wenn die normale Suche nichts findet.

## Wichtige Einstellungen

Alle unter **Globale Einstellungen → Performance**.

### Suchparallelität

Max. parallele Live-Suchen (Standard: 1), Max. parallele Fallback-Suchen, Max. parallele Cache-Suchen.

### Suchtiefe

Max. Trades zurückgeben, Max. Angebote pro Ware, Früh-Abbrechen-Schwelle.

### Chunking

Batch-Chunk-Größe und Early-Exit-Schwelle begrenzen, wie viel eine Suche in einem Durchgang prüft.

## Empfohlene Profile

**Kleine Flotte (1–10 Schiffe):** Alles auf Standard.

**Mittlere Flotte (10–30 Schiffe):** Max. parallele Live-Suchen: 2.

**Große Flotte (30–50 Schiffe):** Live-Suchen 2–3, Cache-Suchen 4–5.

**Sehr große Flotte (50+ Schiffe):** Mehr parallele Suchen, geringere Suchtiefe, Cache übernimmt die Arbeit.

## Fehlerbehebung

**Schiffe finden zu langsam Trades** – Parallele Live-Suchen erhöhen. Flottenkoordination eingeschaltet lassen, damit Schiffe den Cache nutzen.

**Spiel ruckelt bei Suche** – Parallele Live-Suchen senken. Early-Exit-Schwelle senken, damit jede Suche früher aufhört.

**Suchslots scheinen blockiert** – „Alle Suchsperren freigeben“ in Globalen Einstellungen nutzen.
