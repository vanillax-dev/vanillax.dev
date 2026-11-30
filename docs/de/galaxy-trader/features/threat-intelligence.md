---
title: "Bedrohungserkennung"
lang: de
original_id: 50
translation_id: 13
original_url: "https://crapcode.dev/de/features/threat-intelligence.html"
exported: 2026-10-15
---

Automatische Bedrohungserkennung und Blacklisting

# Übersicht

Ab Level 6 erkennen Ihre Händler feindliche Schiffe und meiden gefährliche Sektoren. Das Bedrohungserkennungs-System überwacht Fraktionsbeziehungen und Sektorsicherheit.

Steuerung: Bedrohungsvermeidung in Globalen Einstellungen (standardmäßig aus). Mit Bedrohungsvermeidung an, aber **Dynamische Blacklist** aus: Erkennung und Meldungen bleiben, ohne dass Erkennungen die Flotten-Blacklist beschreiben.

## Ablauf

Bei aktivierter Bedrohungsvermeidung:

- Fraktionsbeziehungen entlang der Routen überwachen
- Feindliche Schiffe in bereisten Sektoren erkennen
- Gefährliche Sektoren meiden
- Um Blacklist-Bereiche herum umleiten
- Flucht-Benachrichtigungen bei Bedrohungen

## Sektor-Blacklist

**Dynamische Blacklist:** Sektoren mit Bedrohungsstufe 3+ (einstellbar) werden automatisch gesperrt. Nur **Kampfschiffe** (Zweck Kampf) können Sektoren sperren — zivile GT-Schiffe lösen keine Sperre mehr aus (Flottenwarnungen bleiben).

**Feindliche Fraktions-Sektoren:** Alle Sektoren feindlicher Fraktionen werden gesperrt.

**Manuelle Ausnahme:** Sektor-Whitelist pro Schiff hebt spezifische Sektoren von der Blacklist aus.

**Verteidigungsstationen:** Eine spielereigene Verteidigungsstation in einem Sektor kann diesen von der Blacklist entfernen.

## Sektor-Kontextmenü (Karte)

Rechtsklick auf einen **Sektor auf der Karte** → **Galaxy Trader**. Diese Aktionen steuern die Flotten-Reise-Blacklist und die aktuelle Bedrohungsfolge für diesen Sektor (getrennt von der **Sektor-Whitelist** am einzelnen Schiffsbefehl):

| Aktion | Wirkung |
|---|---|
| **GT Sektor-Diagnose** | Blacklist-Bericht für diesen Sektor: Urteil, Eintrag auf der GT-Flotten-Blacklist, Bedrohungsdaten, verfolgte Feinde und alle permanenten Pins galaxieweit. **Clear Orphans + Resync** im Panel, wenn ein Sektor nach verschwundenen Feinden gesperrt bleibt. Vollständiger Bericht auch im Spiel-Log. |
| **Sperrliste hinzufügen (dauerhaft)** / **Sperrliste entfernen (dauerhaft)** | Zeigt Hinzufügen, wenn der Sektor nicht gepinnt ist, und Entfernen, wenn er es ist. Ein Sektor steht nur auf einer der beiden Listen. Hinzufügen nimmt einen dauerhaften Freigabelisten-Pin weg. |
| **Freigabeliste hinzufügen (dauerhaft)** / **Freigabeliste entfernen (dauerhaft)** | Zeigt Hinzufügen, wenn der Sektor nicht gepinnt ist, und Entfernen, wenn er es ist. Solange der Pin gilt, wird der Sektor bei Feinderkennung nicht automatisch gesperrt, und die aktuelle Auto-Sperre fällt. Hinzufügen nimmt einen dauerhaften Sperrlisten-Pin weg. |
| **Ignorieren (diese Bedrohung)** | Beendet die **aktuelle** Bedrohungsfolge (ähnlich wie Entfernen in der Reichs-Blacklist-UI). Entfernt **keine** permanenten Schwarz- oder Weißlisten-Pins. Dieselben Feinde sperren den Sektor erst wieder, wenn ein wirklich neuer Gegner erscheint. |

Permanente Pins gelten spielstandweit. Die **Sektor-Whitelist** am Befehl gilt nur für Schiffe mit genau dieser Einstellung (Untergebene erben sie vom Kommandanten) — nicht für den ganzen Spielstand.

## Einstellungen

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Bedrohungsvermeidung aktivieren | Aus | An/Aus | Hauptschalter |
| Feindliche Beziehungs-Schwelle | -20% | -100% bis 0% | Ab hier gilt Fraktion als feindlich |
| Dynamische Blacklist nutzen | Aus | An/Aus | Sektoren automatisch blacklisten |
| Feindliche Fraktions-Sektoren blockieren | An | An/Aus |  |
| Blacklist-Bedrohungsstufe | 3 | 1–5 | Min. Stufe für Blacklist |
| Max. Blacklist-Umweg | 2 | 0–20 | Zusätzliche Sprünge beim Umfahren von Blacklist-Sektoren gegenüber dem kürzesten Weg ohne Blacklist. 0 = keine Umwege. Flucht aus einem gesperrten Sektor ist nicht begrenzt. |

## Bedrohungs-Reaktion

1. Sektor wird bewertet
2. Bei Gefahr: Sektor meiden/verlassen
3. Alternative Routen suchen
4. Keine sichere Route: isolierter Handelsmodus
5. Flucht-Benachrichtigungen

## Wechselwirkung

- **Flottenkoordination:** Bedrohungsdaten werden geteilt
- **Auto-Reparatur:** Ab Level 12 bei Schaden
- **Defensive Ausrüstung:** Level 15 Auffüllung

## Tipps

Zunächst deaktiviert lassen bei kleiner Flotte. Feindliche Beziehungs-Schwelle -20% ist ein guter Start. Bei zu vielen gesperrten Sektoren: Blacklist-Bedrohungsstufe anheben. **GT Sektor-Diagnose** auf der Karte oder **GT Diagnose** am Schiff zeigt Blacklist-Status.
