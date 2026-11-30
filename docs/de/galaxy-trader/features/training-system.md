---
title: "Trainingssystem"
lang: de
original_id: 46
translation_id: 8
original_url: "https://crapcode.dev/de/features/training-system.html"
exported: 2026-10-15
---

Zertifizierungen und Levelaufstieg

## Übersicht

Bei Level 3, 6, 9 und 12 müssen Piloten eine Zertifizierungsprüfung bestehen, bevor sie weiter EP verdienen können. Das entspricht echter Fertigkeitsentwicklung. Die Prüfungen markieren Rangübergänge: Lehrling→Kurier, Kurier→Lieferant, Lieferant→Händler, Händler→Kaufmann.

Level 15 (Fernhändler) erfordert kein Training — allein durch Erfahrung.

**Nur Vanilla-EP:** Ist in den [globalen Einstellungen](../management/global-settings.md) „Verwenden Sie nur Vanilla XP“ eingeschaltet, entfallen die Galaxy-Trader-Zertifizierungen bei Level 3, 6, 9 und 12 — die folgenden Abläufe für automatisches und manuelles Training gelten dann nicht; die Entwicklung läuft über die X4-Fertigkeit Pilotieren. Level-Up-Popups und GT-EP entfallen ebenfalls. Der Text unten beschreibt den Standard (GT-EP, Option aus).

## Handelsakademie (optionale Beförderung)

Getrennt von der Zertifizierung: Rechtsklick auf GT-Schiff → **Handelsakademie** für bezahlte Kurse auf Level 4, 7 oder 13. Mit **Training abbrechen** Einschreibung oder laufendes Training beenden. Siehe [Handelsakademie](trading-academy.md). Abschluss zählt wie Pflichttraining für **Autoskalierung**.

## Automatisches vs. manuelles Training

### Automatisches Training (Standard)

Wenn **Automatisches Training** in den Globalen Einstellungen aktiv ist:

- Das System sucht automatisch die **nächste erreichbare Handelsstation** (nicht begrenzt durch die Sprung-Regler des Handelsbefehls).
- Das Schiff fliegt dorthin, dockt, zahlt die Lizenzgebühr und absolviert die Prüfung.
- Es werden nur **Handelsstationen** gesucht — keine Werften, Wharfs oder Ausrüstungsdocks.

### Manuelles Training (Zum Training schicken)

Bei deaktiviertem Auto-Training: Der Button **Zum Training schicken** erscheint in der Flottenverwaltungs-UI. Sie müssen Piloten bei Level 3, 6, 9 und 12 manuell schicken.

### Manuelles Andocken

Sie können auch manuell an einer Station andocken: **Handelsstationen**, **Werften, Wharfs und Ausrüstungsdocks** qualifizieren, sobald das Schiff angedockt hat. Das System sucht nur Handelsstationen, aber manuelles Andocken an Werft/Ausrüstungsdock funktioniert.

## Trainings-Level und Kosten

| Level | Zertifizierung | Lizenzgebühr | Dauer |
|---|---|---|---|
| 3 | Kurier | 5.000 Cr | ~15 Min |
| 6 | Lieferant | 12.000 Cr | ~20 Min |
| 9 | Händler | 35.000 Cr | ~25 Min |
| 12 | Kaufmann | 100.000 Cr | ~30 Min |

## Gültige Trainingsstationen

| Methode | Gesuchte Stationstypen | Akzeptiert bei Andocken |
|---|---|---|
| Automatisch / Zum Training schicken | **Nur Handelsstationen** | — |
| Manuelles Andocken | — | Handelsstationen, Werften, Wharfs, Ausrüstungsdocks |

## Trainingsdauer

Basiszeit (10 Min) plus 60 Sekunden pro Management-Level. Level-12-Prüfung etwa 22 Min gesamt. Bei Unterbrechung sucht das System eine alternative Station.

## Ablauf beim Training

1. Pilot erreicht Trainings-Level
2. EP-Pause bis Abschluss
3. Schiff fliegt zur Handelsstation
4. Lizenzgebühr wird abgezogen
5. Training läuft
6. Zertifizierung für nächste Stufe
7. EP läuft weiter, Handel geht weiter

## Wenn Sie sich Training nicht leisten können

EP bleibt blockiert, das Schiff handelt weiter, Benachrichtigung mit Kostenangabe. System prüft nach dem nächsten Handel erneut. Für Level 12 (100.000 Cr) budgetieren.

## Einstellungen

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Automatisches Training | An | An/Aus | Schiffe fliegen automatisch zum Training |
| Trainings-Cooldown | 10 Min | 1–30 Min | Mindestabstand zwischen Trainings-Sitzungen |

## Fehlerbehebung

**Training startet nicht:** Auto-Training prüfen, **erreichbare** Handelsstation vorhanden, genug Credits.

**Pilot fest:** Muss physisch an einer gültigen Station andocken. Falls keine Handelsstation erreichbar: manuell an Werft/Ausrüstungsdock andocken.

**Training wird unterbrochen:** Keine manuellen Befehle während des Trainings.

## Tipps

Positionieren Sie Schiffe vorab in der Nähe von Handelsstationen. Lizenzgebühren addieren sich: 5.000+12.000+35.000+100.000 = 152.000 Cr von Level 1 bis 15. Bei vielen Händlern die Schulungen verteilen.
