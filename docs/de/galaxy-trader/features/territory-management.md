---
title: "Territoriumsverwaltung"
lang: de
original_id: 48
translation_id: 11
original_url: "https://crapcode.dev/de/features/territory-management.html"
exported: 2026-10-15
---

Heimatsektoren und Reichweitenkontrolle

## Ablauf

Jedes Galaxy Trader-Schiff operiert von einer Heimatbasis — einem Sektor oder einer Station. Diese definiert das Territorium für die Handelssuche. Der Handels-Cache ist pro Heimatsektor organisiert. Schiffe im gleichen Heimatsektor teilen einen Cache; verschiedene Heimatsektoren = getrennte Caches.

## Warum die Heimatbasis wichtig ist

- **Suchreichweite:** Max Kauf-/Verkaufs-Distanz von der Heimatbasis
- **Cache-Teilen:** Gleicher Heimatsektor = gemeinsamer Cache
- **Marktabdeckung:** Verschiedene Heimatbasen = Abdeckung verschiedener Galaxie-Bereiche
- **Wettbewerb:** Reservierungssystem mildert Konkurrenz bei gleicher Heimatbasis

## Strategien

### Flotte verteilen

Schiffe auf mehrere Heimatsektoren verteilen: bessere Marktabdeckung, mehr Vielfalt, weniger Konkurrenz.

### Gute Heimatsektoren wählen

In der Nähe vieler Stationen, an Kreuzungen zwischen Regionen, nicht in feindlichem Gebiet (außer Bedrohungsvermeidung aktiv), anders als bei anderen Schiffen.

### Sektor vs. Station

Sektor = flexibler; Station = stärkere Bindung an einen Ort (z.B. eigene Stationen).

## Flottenkoordination und Territorien

Bei aktivierter Flottenkoordination teilen Schiffe mit gleichem Heimatsektor profitable Routen, respektieren Reservierungen und verteilen sich auf verfügbare Chancen.

## Konfliktvermeidung

Das Reservierungssystem verhindert, dass zwei Schiffe denselben Trade nehmen.

## Cache-Verhalten

Der gemeinsame Cache ist der Hauptvorteil: Schiff A findet Routen, Schiffe B und C mit gleichem Heimatsektor profitieren. Caches sind pro Heimatsektor.

## Tipps

Mit zwei oder drei Heimatsektoren starten. Bei vielen untätigen Schiffen im gleichen Sektor: einige in einen neuen Sektor versetzen. Diagnose-Werkzeug zeigt Heimatsektor und Cache-Status.

## Fehlerbehebung

**Schiffe untätig:** Heimatbasis prüfen, Reichweite (Level), Cache-Befüllung.

**Zu viel Überlappung:** Mehr Heimatsektoren, weniger Schiffe pro Sektor.

**Schlechte Abdeckung:** Neues Schiff mit Heimatbasis in dieser Region.

**Heimatbasis ändern:** Über die Galaxy Trader-Befehlsbearbeitung. Neuer Cache startet frisch.
