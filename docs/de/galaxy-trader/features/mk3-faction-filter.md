---
title: "MK3-Fraktionsfilter"
lang: de
original_id: 31
translation_id: 6
original_url: "https://crapcode.dev/de/features/mk3-faction-filter.html"
exported: 2026-10-15
---

Handel mit bestimmten Fraktionen blockieren

# Übersicht

Der **MK3-Fraktionsfilter** ermöglicht es Flottenkommandanten, den Handel mit bestimmten Fraktionen zu blockieren. Schiffe und ihre Untergebenen kaufen nicht bei und verkaufen nicht an Stationen blockierter Fraktionen.

Die Liste wird dynamisch erstellt und funktioniert auch für Mod-Fraktionen wie SWI.

## Wer kann ihn nutzen?

Nur **MK3-Flottenkommandanten** – Schiffe mit dem Galaxy Trader-MK3-Befehl *und* zugewiesenen Untergebenen. Einzelne MK3-Händler haben keinen Zugang zum Fraktionsfilter.

![faction blacklist](../../../assets/images/galaxy-trader/faction-blacklist-placeholder.svg)

## So öffnen Sie ihn

1. Rechtsklick auf das **Kommandantenschiff** (das mit Untergebenen).
2. **Galaxy Trader** im Kontextmenü öffnen.
3. **MK3-Fraktions-Blacklist** auswählen.

Sie können ihn auch über die [Flottenverwaltung (IN ENTWICKLUNG)](../management/fleet-management-ui.md) öffnen – Rechtsklick auf einen Kommandanten im Flottenpanel und dieselbe Option wählen.

## Was er bewirkt

- **Blockiert Handel** – Der Kommandant und alle Untergebenen kaufen nicht bei und verkaufen nicht an Stationen der Fraktionen in der Blacklist.
- **Flottenweise Steuerung** – Jeder Kommandant kann seine eigene Blacklist haben. Unterschiedliche Flotten können unterschiedliche Fraktionen meiden.
- **Einsatzfälle:**
- Handel mit Fraktionen vermeiden, mit denen Sie im Krieg stehen
- Fraktionen, die Sie ablehnen, nicht unterstützen
- Händler aus feindlichem Gebiet fernhalten in Kombination mit Bedrohungsvermeidung
- Eine Flotte isolieren, sodass sie nur mit Verbündeten handelt

## Vererbung

Untergebene **erben** die Fraktions-Blacklist des Kommandanten. Wenn Sie beim Kommandanten eine Fraktion hinzufügen oder entfernen, gilt die Änderung sofort für die ganze Flotte. Sie konfigurieren die Blacklist nicht für jeden Untergebenen einzeln.

## Schiffsbenennung

Schiffe mit einer benutzerdefinierten Fraktions-Blacklist können ein Präfix (z. B. **CB** für „Custom Blacklist“) im Namen anzeigen. So erkennen Sie auf einen Blick, welche Flotten Einschränkungen haben.

Das Präfix konfigurieren Sie unter [Globale Einstellungen](../management/global-settings.md) → Schiffsbenennung → **Custom-Blacklist-Tag**. Standard ist „CB“.
