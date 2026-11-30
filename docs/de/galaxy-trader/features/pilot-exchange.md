---
title: "Pilotenaustausch"
lang: de
original_id: 37
translation_id: 21
original_url: "https://crapcode.dev/de/features/pilot-redistribution.html"
exported: 2026-10-15
---

## Übersicht

**Pilotenaustausch** hilft Ihnen, die besten Piloten auf die größten Schiffe zu legen. Der Planer ordnet Piloten-Level der Schiffsklasse zu (höchstes Level auf dem größten Rumpf) und schlägt nur **klassenübergreifende** Tausche vor, die keine Leistungsmalus verursachen. Sie prüfen den Plan in einer Übersicht — ähnlich wie bei der Handelsakademie — und bestätigen erst dann.

Dies ersetzt die frühere Ein-Klick-Aktion *Piloten umverteilen*. Alle Piloten-Umschichtungen laufen jetzt über den Pilotenaustausch.

## So starten Sie

Öffnen Sie den Bereich **Galaxy Trader** im Kontextmenü. Welche Aktion erscheint, hängt vom Rechtsklick-Ziel und der Kartenauswahl ab:

| Menüeintrag | Wann sichtbar | Umfang |
|---|---|---|
| **Piloten tauschen (Auswahl)** | Genau zwei Ihrer Schiffe sind auf der Karte markiert | Diese beiden Schiffe, auch ohne Galaxy-Trader-Dienst. Das Schiff, das Sie selbst fliegen, ist nie dabei. |
| **Piloten tauschen (Flotte)** | Flottenkommandant mit Untergebenen (und weniger als zwei markierte GT-Schiffe) | Kommandant plus alle berechtigten Untergebenen dieser Flotte |
| **Piloten tauschen (alle GT-Schiffe)** | Ihr Spieler-Hauptquartier (HQ-Station) | Alle berechtigten GT-Schiffe im Imperium |

## Ablauf

1. Einen der Einträge wählen. Das Spiel aktualisiert die Piloten-Level und erstellt einen **Pilotenaustausch-Plan**.
2. **Geplante Tausche** und **Unverändert** prüfen (mit kurzer Begründung, wenn kein Tausch vorgeschlagen wird).
3. Mit **Bestätigen** starten. Jedes Schiff eines Tauschpaares fliegt zur **nächst erreichbaren Station mit freiem Andockplatz** — Partner müssen nicht dieselbe Station nutzen.
4. Während Andocken und Tausch zeigen Schiffsnamen das Tag **[PE]**. Es verschwindet nach Abschluss.
5. Ein Logbucheintrag bestätigt durchgeführte Tausche.

## Voraussetzungen

- **Zwei markierte Schiffe** — Markieren Sie genau zwei eigene Schiffe. Das gilt für beliebige Piloten, auch wenn die Schiffe keinen Galaxy-Trader-Befehl fahren. Ein Pilot ohne Galaxy-Trader-Eintrag nutzt im Plan die Vanilla-Pilotenfertigkeit.
- **Flotte, Hauptquartier und größere Auswahl** — Hier zählen nur Schiffe mit Galaxy-Trader-Befehl (MK1, MK2, MK3, MK4, Miner) oder **Nachahmen** unter einem Kommandanten mit GT-Befehl, und mit Galaxy-Trader-Piloteneintrag.
- **Ihr aktuelles Schiff** — Das Schiff, das Sie selbst fliegen, nimmt nie am Tausch teil.
- **Nicht bereits beschäftigt** — Schiffe mit laufendem oder geplantem Pilotenaustausch werden übersprungen.

## Tauschregeln

- **Nur klassenübergreifend** — Keine Tausche zwischen zwei S-, M-, L- oder XL-Schiffen.
- **Klassen-Mindeststufen** — Ein Tausch wird nur geplant, wenn jeder Pilot die Mindeststufe für das Zielschiff erfüllt (S: 1+, M: 3+, L: 6+, XL: 9+). Das ist keine Schiffsmod-Strafe — GT installiert seit v0.15.17 keine Verlangsamungsmods mehr bei unpassenden Piloten.
- **Inversionen beheben** — Der Planer zielt auf Fälle, in denen ein höherstufiger Pilot auf einem kleineren Schiff sitzt als ein niedrigerstufiger auf einem größeren.
- **Schutz des Flottenkommandanten** — Ein Kommandant erhält keinen Piloten mit niedrigerem Level als aktuell.
- **Ausbildung blockiert** — Piloten in Ausbildung oder mit ausstehender Pflichtausbildung sind ausgeschlossen.

## Plan-Übersicht — häufige Meldungen

| Meldung | Bedeutung |
|---|---|
| Bereits optimal für diese Schiffsklasse | Der Pilot passt bereits zur Rumpfgröße; kein Tausch nötig. |
| Flottenkommandant — erhält keinen Piloten mit niedrigerem Level | Der Kommandant wird vor Herabstufungen geschützt. |
| Klassenübergreifender Tausch würde Pilot-Leistungsmalus verursachen | Der zugewiesene Pilot erfüllt nicht die Mindeststufe für diese Schiffsklasse; der Planer überspringt den Tausch. |
| Kein Partner anderer Klasse in der Auswahl | Zu wenig verschiedene Schiffsklassen im Umfang. |
| Bereits für Pilotenaustausch eingeplant | Das Schiff ist schon in einem laufenden Austausch. |
| Pilot befindet sich in Ausbildung / Pilot gesperrt — Ausbildung erforderlich | Ausbildungsstatus verhindert den Wechsel. |
| Piloten sind bereits passend verteilt | Keine sinnvollen Tausche für diesen Umfang. |
| … → keine passende Station gefunden | Keine erreichbare Station mit freiem Platz gefunden. |

## Tipps

- Pilotenaustausch nach neuen Schiffen oder bei Fehlbesetzung (niedrige Piloten auf L/XL, erfahrene auf S/M).
- **Piloten tauschen (Flotte)** ist der Nachfolger der früheren Kommandanten-Umverteilung — gleiches Ziel, aber mit Planbestätigung.
- Karten-Mehrfachauswahl eignet sich für Tausche über getrennte Flotten hinweg, ohne das ganze Imperium anzufassen.
- HQ-Umfang ist mächtig — Plan vor empire-weitem Bestätigen sorgfältig prüfen.
- Große Schiffe und Stationskapazität können einzelne Paare verzögern; Andockplätze werden pro Schiff unabhängig vergeben.

## Befördern vs. Pilotenaustausch

**Pilotenaustausch** tauscht Kapitäne zwischen Schiffen, um Level und Rumpfgröße abzugleichen. **Befördern** weist einen Untergebenen einem anderen Kommandanten zu — beim Aufteilen einer Flotte oder wenn ein Schiff neuer Kommandant werden soll. Rechtsklick auf Untergebenen → Befördern → neuen Kommandanten wählen. Siehe [Flottenverwaltung (IN ENTWICKLUNG)](../management/fleet-management-ui.md) für das vollständige Kontextmenü.
