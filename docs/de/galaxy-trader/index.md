---
title: "Galaxy Trader für X4: Foundations"
lang: de
original_id: 41
translation_id: 1
original_url: "https://crapcode.dev/de/index.html"
exported: 2026-10-15
---

Galaxy Trader ist ein automatischer Handels-Mod für X4: Foundations. Sie weisen einem Schiff einen Befehl zu. Es sucht Handelsrouten, fliegt sie, und der Pilot sammelt Erfahrung.

## Was macht es?

Der Handels-Cache sorgt dafür, dass nicht jedes Schiff den ganzen Markt neu durchsucht. Das erste Schiff in einem Heimatsektor macht diese Suche. Schiffe mit demselben Heimatsektor übernehmen die Routen. Eine kurze Reservierung hindert zwei Schiffe daran, denselben Handel zu nehmen. [Flottenkoordination](features/fleet-coordination.md) macht das, und sie ist in den [Globalen Einstellungen](management/global-settings.md) standardmäßig an. Der Großteil der Flotte liest danach den Cache. Nur wenige Schiffe suchen gleichzeitig live. Wie Suche, Cache und Reservierung zusammenhängen, steht unter [Wie Handel funktioniert](getting-started/how-trading-works.md).

- **Handels-Cache** — Gemeinsame Routen für Schiffe mit demselben Heimatsektor. Spätere Schiffe überspringen die volle Marktsuche.
- **Pilot-Fortschritt** — Piloten verdienen EP bei jedem Handel, steigen durch sechs Ränge auf (vom Lehrling bis zum Fernhändler) und schalten neue Fähigkeiten frei. Höherlevel-Piloten handeln weiter entfernt, weichen Bedrohungen aus, reparieren sich selbst und füllen defensive Ausrüstung automatisch auf.
- **Handelsbefehle** — **MK3** sucht Gewinn auf dem offenen Markt. **MK4** versorgt Ihre Stationen. **MK2** bewegt Waren zwischen Stationen, die Sie eintragen. **MK1** verkauft die Produkte einer Ihrer Stationen. Der **Galaxy Miner** baut Ressourcen ab und liefert sie.
- **Bedrohungserkennung** — Piloten erkennen feindliche Schiffe, setzen gefährliche Sektoren auf die Blacklist und weichen Bedrohungen aus.
- **Automatische Wartung** — Schiffe reparieren sich bei Beschädigung selbst, füllen Gegenmaßnahmen und Drohnen auf.
- **Schiffmodifikationen** — Motor- und Schiffmods werden automatisch je nach Pilotenlevel installiert.
- **Dynamische Schiffsbenennung** — Schiffsnamen zeigen Rang, Level, EP und aktuelle Tätigkeit in Echtzeit.
- **Ingame-Flottenverwaltung (in Entwicklung)** — Ein dediziertes Flottenpanel zeigt alle Händler auf einen Blick.
- **Leistungsstarke Diagnostik** — Rechtsklick auf einen Händler für einen vollständigen Diagnosebericht.
- **MK3-Fraktionsfilter** — Flottenkommandanten können den Handel mit bestimmten Fraktionen sperren.

## Erste Schritte

Wenn Sie neu bei Galaxy Trader sind, starten Sie hier:

1. [Installation](getting-started/installation.md) — Wie Sie den Mod installieren
2. [Schnellstart-Guide](getting-started/quick-start-guide.md) — Ihren ersten Händler in fünf Minuten starten
3. [Schiffsbefehls-Einstellungen](getting-started/ship-order-settings/index.md) — Alle Pro-Schiff-Einstellungen erklärt

## Funktions-Guides

Alle Funktionen mit Links zu ihren Anleitungen stehen unter [Funktionen](features/index.md).

## Verwaltung & Konfiguration

- [Globale Einstellungen](management/global-settings.md) — Das zentrale Einstellungsmenü
- [Flottenverwaltung-UI](management/fleet-management-ui.md) (in Entwicklung) — Das Flottenübersichts-Panel
- [Pilotenaustausch](features/pilot-exchange.md) — Höchstlevel-Piloten den größten Schiffen zuordnen
- [Diagnose-Werkzeug](features/diagnose-tool.md) — Diagnostik für einzelne Schiffe
- [Performance-Optimierung](help/performance-tuning.md) — Optimierung für große Flotten

## Hilfe

- [Häufig gestellte Fragen](faq.md) — FAQ
- [Fehlerbehebung](help/troubleshooting.md) — Häufige Probleme und Lösungen
- [Unterstützung](support.md) — Wo Sie Hilfe finden
