---
title: "Handelsakademie"
lang: de
original_id: 82
translation_id: 81
original_url: "https://crapcode.dev/de/features/handelsakademie.html"
exported: 2026-10-15
---

Bezahlte Akademie-Kurse zur gezielten Beförderung — getrennt von der automatischen Zertifizierung bei Level 3, 6, 9 und 12.

## Übersicht

Die **Handelsakademie** schickt einen Galaxy-Trader-Piloten zu einer Handelsstation für einen bezahlten Kurs, der ihn auf ein gewähltes Level befördert — ohne auf natürliche EP zu warten. Es nutzt dieselbe Andock-und-Trainieren-Pipeline wie die normale Zertifizierung, aber Sie wählen das Ziellevel und zahlen eine kursabhängige Gebühr nach dem noch fehlenden Levelabstand.

Die Akademie ist nur verfügbar, wenn **„Verwenden Sie nur Vanilla XP“** in den [Globalen Einstellungen](../management/global-settings.md) **aus** ist. Sie ersetzt nicht die Pflicht-Zertifizierungen bei Level 3, 6, 9 und 12 — siehe [Trainingssystem](training-system.md).

## So öffnen Sie sie

1. Rechtsklick auf ein spielereigenes Schiff mit Galaxy-Trader-Befehl (MK1, MK2, MK3, MK4 Versorgung oder Galaxy Miner — direkt oder als gültiger Untergebener).

2. Abschnitt **Galaxy Trader** im Kontextmenü.

3. **Handelsakademie** wählen.

4. Kurs im Untermenü wählen. Jeder Button zeigt Ihre personalisierten **Kosten** und **Dauer**.

Der Menüeintrag fehlt, wenn der Pilot bereits das höchste Akademie-Level (Meisterhändler, Level 13) erreicht hat oder darüber liegt.

Ein neuer Kurs, während bereits einer läuft, bricht den laufenden Kurs ab. Der neue Kurs berechnet seine Gebühr trotzdem.

## Training abbrechen

Rechtsklick auf ein Spielerschiff mit Akademie-Einschreibung, manueller Trainingswarteschlange, laufendem Training oder aktivem DockAndTrain → **Galaxy Trader** → **Training abbrechen**. Das beendet den Lauf dauerhaft: Einschreibung und Warteschlange werden gelöscht, die EP-Sperre fällt, DockAndTrain wird abgebrochen und ein Andock-Warten beendet, damit Training nicht neu gestartet wird. Gilt für GT- und Nicht-GT-Schiffe.

## Kurse

| Kurs | Ziel-Level | Listenpreis (Level-1-Pilot) | Listen-Dauer (Level-1-Pilot) |
|---|---|---|---|
| Lehrling | 4 | 500.000 Cr | ~10 Minuten |
| Händler | 7 | 1.500.000 Cr | ~20 Minuten |
| Meisterhändler | 13 | 3.000.000 Cr | ~30 Minuten |

Die Preise gelten für einen **Level-1-Piloten**. Höhere Piloten zahlen weniger (mindestens 5 % des Listenpreises); die Dauer skaliert ebenfalls (mindestens etwa 5 Minuten). Angezeigte Kosten und Zeit entsprechen der tatsächlichen Dock-Wartezeit.

## Ablauf nach Anmeldung

- Der Galaxy-Trader-Befehl bleibt aktiv. Der Akademie-Lauf wird **in die Befehlsliste eingereiht** — ein laufender Handels- oder Abbau-Schritt wird nicht sofort abgebrochen.
- Untergebene beenden zuerst die aktuelle Aufgabe und fliegen dann zur nächsten Handelsstation.
- Während des Kurses bleiben sichtbares **Level und Rang auf dem EP-Stand vor dem Kurs**. Die Beförderung gilt erst nach Abschluss beim Abdocken.
- Die Gebühr wird beim **Andocken an der Trainingsstation** abgebucht, nicht beim Klick im Menü.
- Nach Abschluss wird EP auf die neue Level-Schwelle aufgefüllt, damit der Rang nicht zurückfällt.

## Wenn etwas schiefgeht

**Nicht genug Credits am Dock:** Kurs abgebrochen, keine Gebühr, Schiff setzt den vorherigen Befehl fort — mit Meldung.

**Kurs nicht verfügbar:** Kein Kurs auf oder unter dem aktuellen Pilotenlevel.

**Zu wenig Geld beim Klick:** Anmeldung sofort abgelehnt — das Schiff startet nicht.

## Akademie vs. automatische Zertifizierung

|  | Handelsakademie | Auto-/Manuelles Training |
|---|---|---|
| Wann | Frei wählbar (Level 4, 7, 13) | Pflicht bei Level 3, 6, 9, 12 |
| Start | Kontextmenü → Handelsakademie | Auto-Training, Zum Training schicken, manuelles Docken |
| Gebühr | Beim Andocken | Beim Andocken |
| Sprungreichweite | Abschluss zählt wie Pflichttraining für **Autoskalierung** | Löst Autoskalierung ebenfalls aus, wenn aktiv |

## Tipps

- Akademie nutzen, um schneller Level 4, 7 oder 13 zu erreichen — nicht um Prüfungen bei 3 / 6 / 9 / 12 zu umgehen.
- Genug Credits während des Anflugs bereithalten.
- Nach Abschluss **Autoskalierung** am Befehl aktivieren, wenn Sprung-Regler automatisch auf die neue Piloten-Stufe springen sollen.
