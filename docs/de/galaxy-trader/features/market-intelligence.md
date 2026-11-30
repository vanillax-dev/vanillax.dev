---
title: "Marktintelligenz"
lang: de
original_id: 54
translation_id: 17
original_url: "https://crapcode.dev/de/features/market-intelligence.html"
exported: 2026-10-15
---

Wie Schiffe Marktdaten sammeln und teilen

## Übersicht

Galaxy Trader führt keine Trades blind aus. Es sammelt Marktdaten und teilt sie in der Flotte. Die Marktintelligenz macht Flottenkoordination möglich: Schiffe lernen voneinander.

## Der Handels-Cache

Wenn ein Schiff profitable Routen durch eine Live-Suche findet, werden diese in einem gemeinsamen Cache pro Heimatsektor gespeichert. Andere Schiffe mit demselben Heimatsektor können diese Routen sofort nutzen. Der Cache-Gewinnschwelle (Standard: 5%) bestimmt, ab welchem Gewinn gecacht wird. Cache-TTL steuert die Lebensdauer. Cache Dropoff Tolerance: maximale Rentabilitätsabnahme, bevor ein Cache-Eintrag abgelehnt wird.

## Markt-Scanning

Während des Betriebs aktualisieren die Schiffe ihre Marktdaten in einem festen Rhythmus. Ist die **Flottenkoordination** in den [globalen Einstellungen](../management/global-settings.md) aktiv, teilen sie ihre Erkenntnisse und vermeiden doppelte Arbeit.

## Gravidar-Intelligenz & Handelsabonnement

Ab Pilot-Level 9 erhalten Schiffe **Gravidar-Intelligenz**: Wenn das Gravidar eine neue Station scannt (mit der der Spieler noch nicht gehandelt hat), aktualisiert die Mod automatisch das Handelsabonnement für diese Station. X4 liefert Handelsangebote nur für Stationen mit Abonnement — ohne diese Aktualisierung wären unentdeckte Stationen für den Händler unsichtbar. Gravidar-Intelligenz stellt sicher, dass im Radarbereich erfasste Stationen für Trades verfügbar werden, ohne vorher andocken oder manuell Kontakt aufnehmen zu müssen.

## Trade-Bewertung

Bei der Bewertung: Gewinnmarge, Distanz (Distanz-Strafe-Einstellung), Verfügbarkeit, Reservierungen. Distanz-Strafe (0–100%): bei 0% nur Gewinn, bei 100% starke Bevorzugung naher Trades. Standard 50%.

## Einstellungen

| Einstellung | Wo | Standard | Funktion |
|---|---|---|---|
| Distanz-Strafe | Schiffsbefehl | 50% | Distanz-Einfluss auf Bewertung |
| Cache-Gewinnschwelle | Globale Einstellungen | 5% | Min. Gewinn zum Cachen |
| Cache-Abgabetoleranz | Globale Einstellungen | 15% | Max. ROI-Abfall vor Ablehnung |
| Handels-Cache aktivieren | Globale Einstellungen | An | Cache-Teilen |

## Tipps

Ein gut befüllter Cache beschleunigt die Trade-Auswahl deutlich. Das Diagnose-Werkzeug zeigt den Cache-Status pro Schiff. Verschiedene Heimatsektoren = verschiedene Caches — verhindert, dass die gesamte Flotte dieselben Trades ansteuert.
