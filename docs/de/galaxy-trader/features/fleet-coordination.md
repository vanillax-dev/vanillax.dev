---
title: "Flottenkoordination"
lang: de
original_id: 47
translation_id: 10
original_url: "https://crapcode.dev/de/features/fleet-coordination.html"
exported: 2026-10-15
---

Handels-Caching und Flotten-Reservierungen

## Übersicht

Bei einem einzelnen Händler ist Koordination kein Thema. Bei fünf, zehn oder fünfzig Schiffen müssen sie zusammenarbeiten statt zu konkurrieren. Galaxy Trader-Flottenkoordination macht das automatisch.

## Der Handels-Cache

Jedes Mal, wenn ein Schiff eine profitable Handelsroute findet, speichert es die Ergebnisse in einem gemeinsamen Cache. Andere Schiffe mit demselben Heimatsektor können diese Routen nutzen statt selbst zu suchen. Der Cache ist pro Heimatsektor. Cache-TTL und Cache-Gewinnschwelle in Globalen Einstellungen. Cache Dropoff Tolerance (Standard: 15%) steuert, wie viel Gewinnrückgang noch akzeptabel ist.

## Flotten-Reservierungen

1. Wenn ein Schiff einen Trade ausführt, erstellt es eine **Reservierung** (ca. 10 Sekunden)
2. Andere Schiffe überspringen diesen Trade
3. Danach übernimmt die Spiele-Kapazitätskoordination.

Dadurch vermeiden mehrere Schiffe, dieselbe Ware von derselben Station zu kaufen.

### Abgelaufene Reservierungen?

Reservierungen laufen nach 10 Sekunden ab. Manuell löschen: Globale Einstellungen → Wartung & Diagnose → Flotten-Reservierungen löschen.

## Spielinterne Koordination

X4 reduziert verfügbare Angebotsmengen, wenn ein Schiff einen Trade erstellt. Galaxy Trader-Reservierungssystem deckt die Lücke vor dem Erstellen der Handelsbefehle.

## Tipps für große Flotten

- **Heimatsektoren verteilen.** Unterschiedliche Heimatsektoren = unterschiedliche Caches und Märkte.
- **Schiffsgrößen mischen.** S schneller, L/XL tragfähiger.
- **Diagnose-Werkzeug** nutzen — bei vielen reservierten Trades Flotte entzerren.
- **„Flotten-Reservierungen löschen“** für Notfälle (z.B. nach altem Spielstand).

## Weitere Seiten

- [Wie Handel funktioniert](../getting-started/how-trading-works.md)
- [Globale Einstellungen](../management/global-settings.md)
- [Performance-Optimierung](../help/performance-tuning.md)
