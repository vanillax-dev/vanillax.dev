---
title: "Globale Einstellungen"
lang: de
original_id: 32
translation_id: 19
original_url: "https://crapcode.dev/de/verwaltung/global-settings.html"
exported: 2026-10-15
---

Das Menü Globale Einstellungen steuert das flottenweite Verhalten für alle Ihre Galaxy Trader-Schiffe. Erreichbar über das Spielmenü unter **ESC → Erweiterungsoptionen → Galaxy Trader MK3: Globale Einstellungen**. Änderungen gelten sofort für jedes Schiff in Ihrer Handelsflotte.

## EP und Training

Standardmäßig nutzt Galaxy Trader die eigene Piloten-Progression (Stufen, Prüfungen, freigeschaltete Reichweite). Mit **Nur Vanilla-EP** (im Spiel: „Verwenden Sie nur Vanilla XP“) steigen Piloten über die normale X4-Fertigkeit **Pilotieren**; EP-Multiplikator, Kommandanten-Bonus und die GT-spezifischen Trainingsoptionen darunter werden im Menü ausgeblendet, weil sie nur zur GT-Progression gehören.

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Nur Vanilla-EP / „Verwenden Sie nur Vanilla XP“ | Aus | An/Aus | Nutzt die X4-Fertigkeit **Pilotieren** und schaltet die Galaxy-Trader-EP-Progression und -Stufenobergrenzen aus. Sprungreichweiten folgen Ihren Befehls-Reglern (bis 25 Sprünge), nicht GT-Stufenobergrenzen. Level-Up-Popups und GT-EP entfallen. |
| Automatisches Training | An | An/Aus | Bei An fliegen Schiffe automatisch zur nächsten Handelstation, wenn Piloten Stufe 3, 6, 9 oder 12 erreichen. Bei Aus über „Zum Training schicken“ in der Flottenverwaltung auslösen. (Nur sichtbar, wenn **Nur Vanilla-EP** aus ist.) |
| EP-Multiplikator | 100% | 50–200% | Beeinflusst, wie schnell Piloten Erfahrung sammeln. Bei 200% steigen sie doppelt so schnell auf. (Nur sichtbar, wenn **Nur Vanilla-EP** aus ist.) |
| Kommandanten-Bonus in % | 10% | 0–50% | Wenn ein Untergebener einen Trade abschließt, geht dieser Prozentsatz seiner EP auch an den Kommandantenpiloten. (Nur sichtbar, wenn **Nur Vanilla-EP** aus ist.) |

## Handelspreisspannen

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Gewinnschwelle Basis | 100 Cr | 0–500 Cr | Mindestgewinn pro Trade bei Stufe 15 für ein mittelgroßes Schiff. Skaliert mit Pilotenstufe und Frachtkapazität. |
| Min. Spielergeld | 1.000 Cr | 1.000–100.000 Cr | Schiffe suchen keine Trades, wenn Ihr Konto unter diesen Betrag fällt. |
| Verkaufsangebotspreis Max | +20% | -100% bis +100% | Maximaler relativer Preis beim Kauf von Stationen. |
| Kaufangebotspreis Min | -20% | -100% bis +100% | Minimaler relativer Preis beim Verkauf an Stationen. |
| Isoliert: Verkaufspreis Max | +100% | -100% bis +100% | Preisspanne für Schiffe, die in einem Sektor festsitzen. |
| Isoliert: Kaufpreis Min | -100% | -100% bis +100% | Kaufpreis für isolierte Schiffe. |
| Fallback: Verkaufspreis Max | +50% | -100% bis +100% | Preisspanne für letzte Rettungssuche. |
| Fallback: Kaufpreis Min | -50% | -100% bis +100% | Fallback-Mindestkaufpreis. |

Die Preisspannen-Einstellungen steuern, wie aggressiv Ihre Schiffe nach Geschäften suchen.

## Flottenkoordination

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Flottenkoordination aktivieren | An | An/Aus | Gesamtschalter für flottenweites Handels-Sharing. |
| Cache-Abgabetoleranz | 15% | 0–50% | Maximaler ROI-Rückgang vom gecachten Wert, bevor ein gecachter Trade abgelehnt wird. |

## Bedrohungsvermeidung

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Bedrohungsvermeidung aktivieren | Aus | An/Aus | Piloten (Stufe 6+) erkennen feindliche Schiffe und meiden gefährliche Sektoren. |
| Feindlichkeits-Schwelle | -20% | -100% bis 0% | Nur Fraktionen mit Beziehungen unter diesem Wert gelten als Bedrohung. |
| Dynamische Blacklist nutzen | Aus | An/Aus | Schwarze gefährliche Sektoren (Bedrohungsstufe 3+) automatisch. |
| Feindliche Fraktionssektoren blockieren | An | An/Aus | Blockiert alle Sektoren feindlicher Fraktionen. |
| Blacklist-Bedrohungsstufe | 3 | 1–5 | Mindest-Bedrohungsstufe zum Blacklisten eines Sektors. |
| Max. Blacklist-Umweg | 2 | 0–20 | Zusätzliche Sprünge beim Umfahren von Blacklist-Sektoren gegenüber dem kürzesten Weg ohne Blacklist. 0 = keine Umwege. Flucht aus einem Blacklist-Sektor ist nicht begrenzt. Standard: 2. |

## Auto-Reparatur

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Auto-Reparatur aktivieren | An | An/Aus | Schiffe fliegen automatisch zur Reparaturstation, wenn die Hülle unter die Schwelle fällt. |
| Hüllen-Reparaturschwelle | 95% | 50–99% | Hüllenprozent, das Auto-Reparatur auslöst. |
| Mindest-Pilotenstufe | 12 | — | Nur Piloten ab dieser Stufe können Auto-Reparatur nutzen. |

## Benachrichtigungen

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Level-Up-Popup-Benachrichtigungen | An | An/Aus | Popup bei Pilotenaufstieg. |
| Einfache Berichtsfrequenz | 1 Min | 0–30 Min | Wie oft Popup-Benachrichtigungen erscheinen. 0 = aus. |
| Umfassende Berichtsfrequenz | 30 Min | 0–60 Min | Wie oft detaillierte Logbucheinträge geschrieben werden. |

## Schiffmodifikationen

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Schiffmodifikationen aktivieren | Aus | An/Aus | Installiert automatisch Handelskonsortiums-**Boni** für Rumpf und Antrieb nach Pilotenstufe und Schiffsklasse, wenn die passende HQ-Forschung abgeschlossen ist. Standardmäßig aus. **Keine Straf-Mods** (seit v0.15.17). **Vom Spieler eingebaute Mods werden nie verändert.** Für eigene Mods zuerst den Galaxy-Trader-Standardbefehl beenden. Details: [Schiffmodifikationen](../features/ship-modifications.md). |

## Defensive Ausrüstung Auto-Nachschub (Stufe 15)

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Auto-Nachschub aktivieren | An | An/Aus | Master Trader (Stufe 15) füllen defensive Ausrüstung automatisch auf. |
| Gegenmaßnahmen auffüllen | An | An/Aus | Auffüllen von Gegenmaßnahmen (alle Schiffsgrößen). |
| Verteidigungsdrohnen auffüllen | An | An/Aus | Auffüllen von Verteidigungsdrohnen (L/XL-Schiffe). |
| Handelsdrohnen auffüllen | An | An/Aus | Auffüllen von Handelsdrohnen (L/XL-Schiffe). |
| Laser Türme auffüllen | An | An/Aus | Auffüllen von Laser-Türmen. |
| Reparaturdrohnen auffüllen | An | An/Aus | Auffüllen von Reparaturdrohnen. |

## Galaxy Miner

Nur sichtbar, wenn **Nur Vanilla-EP** aus ist.

| Einstellung | Standard | Funktion |
|---|---|---|
| Ressourcen-Sonden-Scan nach Pilotenlevel skalieren | Aus | Verkürzt die Sonden-Scan-Wartezeit linear von voller Scanzeit (Stufe 1) auf 5 Sekunden (Stufe 15), nur wenn die Basis-Scanzeit über 5 s liegt. |

## Schiffsbenennung

| Einstellung | Standard | Optionen | Funktion |
|---|---|---|---|
| Schiffsumbenennung aktivieren | Aus | An/Aus | Dynamische Schiffsnamen mit Piloteninfo. Ausschalten stellt den gespeicherten Originalnamen jedes Galaxy-Trader-Schiffs wieder her. |
| EP anzeigen | An | An/Aus + Präfix/Suffix | EP-Wert im Schiffsnamen. |
| Rang anzeigen | An | An/Aus + Präfix/Suffix | Rangtitel anzeigen. |
| Stufe anzeigen | An | An/Aus + Präfix/Suffix | Pilotenstufe anzeigen. |
| Benennungsmodus | Legacy | Legacy / Muster | **Muster** (nur GT-EP): ein **Namensmuster** mit {TOKEN}-Platzhaltern statt Einzel-Umschaltern. |
| Namensmuster | — | Text | Formatzeichenkette im Mustermodus. |
| Heimatsektor anzeigen | Aus | An/Aus + Präfix/Suffix | Heimatsektor aus dem GT-Befehl im Namen. |

## Schiffsstatus-Abkürzungen (Ship State Naming)

Hier legen Sie die Kurzzeichen fest, die bei aktiver **Status-Anzeige** in den dynamischen Schiffsnamen erscheinen (Abschnitt Schiffsbenennung oben). Die Vorgaben entsprechen den englischen Kürzeln und können pro Status geändert werden.

| Status | Standard | Bedeutung |
|---|---|---|
| Handel (Trading) | TD | Schiff handelt aktiv |
| Training | TR | Pilot an einer Trainingsstation |
| Reparatur | RP | Schiff wird repariert |
| Nachschub (Resupply) | RS | Ausrüstung wird aufgefüllt |
| Wartung | MT | Allgemeine Wartung |
| Flucht (Escape) | ES | Flucht aus feindlichem Gebiet |
| Umleitung (Reroute) | RR | Alternative Route wird gesucht |
| Fracht abbauen (Clearance) | CL | Fracht wird abgebaut oder geleert |
| Nicht erreichbar (Unreachable) | UR | Ziel oder Route vorübergehend nicht erreichbar |
| Pilotenaustausch | PE | Andocken oder Tausch während [Pilotenaustausch](../features/pilot-exchange.md) |
| Blockiert | BL | Route ist blockiert |
| Fallback | FB | Notfall-/Fallback-Suche aktiv |
| Isoliert | IS | In einem Sektor eingeschlossen |
| Leerlauf (Idle) | ID | Derzeit keine aktive GT-Aktivität |
| Eigene Blacklist | CB | MK3-Schiff von der Fraktions-Blacklist betroffen (siehe [Schiffsbefehls-Einstellungen](../getting-started/ship-order-settings/index.md)) |

## Zahlenformat

| Einstellung | Standard | Optionen | Funktion |
|---|---|---|---|
| Formatstil | Deutsch | Deutsch/Englisch | Zahlenformatierung. |
| M-Suffix nutzen | An | An/Aus | Große Zahlen mit „M“ abkürzen. |

## Wartung und Diagnose

Aktionsschaltflächen für Flottenwartung:

| Schaltfläche | Funktion |
|---|---|
| Gewinnstatistiken zurücksetzen | Setzt alle Gewinnverfolgungen zurück. |
| Alle blacklisteten Sektoren löschen | Entfernt Sektoren, die Galaxy Trader selbst gesperrt hat. Sektoren, die Sie gepinnt oder selbst eingetragen haben, bleiben. |
| Alle Einstellungen auf Standard | Setzt jede globale Einstellung zurück. |
| Handels-Cache leeren | Löscht den Handels-Cache. |
| Alle Suchsperren freigeben | Löst hängende Suchsperren. |
