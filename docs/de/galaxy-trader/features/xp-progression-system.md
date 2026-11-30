---
title: "XP-Fortschrittssystem"
lang: de
original_id: 43
translation_id: 7
original_url: "https://crapcode.dev/de/features/xp-progression-system.html"
exported: 2026-11-24
---

Wie Piloten EP verdienen und Fähigkeiten freischalten

## Übersicht

Piloten verdienen EP durch erfolgreiche Handelsgeschäfte. Die Menge hängt von der Rentabilität des Handels ab: höhere Gewinne bedeuten mehr EP. Der EP-Multiplikator in den Globalen Einstellungen (50 bis 200 Prozent) lässt Sie den Fortschritt beschleunigen oder verlangsamen.

Die Kommandanten-Bonus-Einstellung vergibt einen Prozentsatz der Untergebenen-EP an den Kommandanten-Piloten. Standard ist 10 Prozent.

Ein anderer Mod kann diese EP seinen eigenen Piloten geben. Siehe die [XP-API](../api/xp-api.md).

## Nur Vanilla-EP

Wenn **Nur Vanilla-EP** bzw. „Verwenden Sie nur Vanilla XP“ in den [globalen Einstellungen](../management/global-settings.md) aktiv ist, gilt nicht mehr dieses 15-Stufen-System von Galaxy Trader. Händler- und Schürfer-Befehle orientieren sich dann an der normalen X4-Fertigkeit **Pilotieren** (Sprungreichweite und zugehörige Regeln wie im Basisspiel). EP aus GT-Trades, die folgende Leveltabelle und GT-Rangtitel entfallen. Zertifizierung und Auto-Training im [Trainingssystem](training-system.md) gelten nur für den Standardmodus (Option aus).

## Level und Ränge

Galaxy Trader nutzt ein 15-Stufen-Management-Fertigkeits-System. Mit steigendem Level schalten Piloten neue Fähigkeiten frei und erhalten Rangtitel. Dieses System ist getrennt von den Piloten-Fertigkeitssternen des Basisspiels. Galaxy Trader verwaltet seine eigene Management-Fertigkeit intern.

**Sprungreichweite:** Im GT-EP-Modus begrenzt jede Stufe, wie weit Befehls-Regler reichen dürfen (Max. Kauf/Verkauf, Abdeckung, Abbau/Verkauf usw.). Der Regler darf das Stufen-Maximum nicht überschreiten; **Autoskalierung** setzt die Werte nach Pflichttraining oder [Handelsakademie](trading-academy.md) auf dieses Maximum.

| Level | Rang | EP erforderlich | Max. Sprünge | Training erforderlich | Freischaltungen |
|---|---|---|---|---|---|
| 1 | Lehrling | 0 | 1 Sprung | — | Grundhandel |
| 2 | Lehrling | 100 | 1 Sprung | — | — |
| 3 | Kurier | 250 | 3 Sprünge | Ja | Erweiterte Reichweite |
| 4 | Kurier | 450 | 3 Sprünge | — | — |
| 5 | Kurier | 700 | 3 Sprünge | — | — |
| 6 | Lieferant | 1.000 | 5 Sprünge | Ja | Bedrohungserkennung |
| 7 | Lieferant | 1.350 | 5 Sprünge | — | — |
| 8 | Lieferant | 1.750 | 5 Sprünge | — | — |
| 9 | Händler | 2.200 | 10 Sprünge | Ja | Gravidar-Intelligenz |
| 10 | Händler | 2.700 | 10 Sprünge | — | — |
| 11 | Händler | 3.250 | 10 Sprünge | — | — |
| 12 | Kaufmann | 3.850 | 15 Sprünge | Ja | Auto-Reparatur |
| 13 | Kaufmann | 4.500 | 15 Sprünge | — | — |
| 14 | Kaufmann | 5.200 | 25 Sprünge | — | — |
| 15 | Fernhändler | 6.000 | 25 Sprünge | — | Defensive Ausrüstung, max. Reichweite |

## Was jeder Level freischaltet

**Level 1–2 (Lehrling):** Grundhandel in **1 Sprung** Reichweite.

**Level 3–5 (Kurier):** Nach der ersten Prüfung steigt die Reichweite auf **3 Sprünge**.

**Level 6–8 (Lieferant):** Reichweite **5 Sprünge**. Bedrohungserkennung wird aktiviert.

**Level 9–11 (Händler):** Reichweite **10 Sprünge**. Gravidar-Intelligenz wird freigeschaltet.

**Level 12–14 (Kaufmann):** **15 Sprünge** ab Level 12, **25 Sprünge** ab Level 14. Auto-Reparatur ab Level 12.

**Level 15 (Fernhändler):** Maximale Sprungreichweite (**25 Sprünge**) und automatische defensive Ausrüstung.

## Trainingsanforderungen

Bei Level 3, 6, 9 und 12 müssen Piloten eine Zertifizierungsprüfung bestehen, bevor sie weiter EP sammeln können. Bei aktiviertem Auto-Training (Standard) fliegen Schiffe automatisch zur nächsten Handelsstation und legen die Prüfung ab. Bei deaktiviertem Auto-Training nutzen Sie „Zum Training schicken“ aus der Flottenverwaltungs-UI oder docken Sie manuell an einer qualifizierten Station (Handelsstation, Werft, Wharf oder Ausrüstungsdock). Siehe das [Trainingssystem](training-system.md) für automatisches vs. manuelles Training.

Level 15 erfordert kein Training. Piloten erreichen den höchsten Rang allein durch Erfahrung. Der Weg vom Lehrling zum Fernhändler soll sich wie echter Karrierefortschritt anfühlen: zuerst Erfahrung sammeln, dann öffnet die Zertifizierung die nächste Stufe der Fähigkeiten.

## Einstellungen

Diese Einstellungen finden Sie in Globalen Einstellungen unter EP und Training:

| Einstellung | Standard | Bereich | Funktion |
|---|---|---|---|
| Automatisches Training | An | An/Aus | Schiffe fliegen bei Bedarf automatisch zum Training |
| EP-Multiplikator | 100% | 50–200% | Wie schnell Piloten EP verdienen |
| Kommandanten-Bonus-Prozent | 10% | 0–50% | Prozentsatz der Untergebenen-EP, der an Kommandanten geht |

## Tipps

Bei 100 Prozent EP-Multiplikator sind etwa 500 Handelsgeschäfte nötig, um Level 15 zu erreichen. Starten Sie Piloten in belebten Sektoren mit vielen Stationen — mehr Handelsmöglichkeiten bedeuten schnelleres Leveln.

Der Schiffsname zeigt Rang, Level und EP, wenn die Schiffsbenennung in den Globalen Einstellungen aktiviert ist.

Waren mit höherem Wert liefern tendenziell mehr EP pro Handel, aber jeder abgeschlossene Handel trägt bei. Langstrecken-Handel kann profitabler und damit EP-lohnender sein. Mehrere gleichzeitige Händler lassen Ihre Flotte insgesamt schneller leveln.

Für schnelleren Fortschritt erhöhen Sie den EP-Multiplikator über 100 Prozent. Für einen graduelleren Anstieg senken Sie ihn. Der Kommandanten-Bonus ist nützlich, wenn Sie Untergebenen-Händler unter einem einzelnen Kommandantenschiff betreiben — der Kommandant erhält einen Anteil ihrer EP und levelt mit.

## Fehlerbehebung

**Keine EP-Gewinne:** Prüfen Sie, ob der EP-Fortschritt in den Globalen Einstellungen aktiviert ist. Bestätigen Sie, dass Schiffe tatsächlich Handelsgeschäfte abschließen. Stellen Sie sicher, dass keine anderen Mods eingreifen.

**Auf einem Trainings-Level fest:** Der Pilot muss physisch an einer qualifizierten Station andocken. Das System sucht nur Handelsstationen; wenn keine erreichbar sind, fliegen Sie manuell zu einer Werft, einem Wharf oder Ausrüstungsdock — die qualifizieren ebenfalls. Prüfen Sie, ob Sie genug Credits für die Lizenzgebühr haben. Siehe [Trainingssystem](training-system.md).

**Langsamer Fortschritt:** Erhöhen Sie den EP-Multiplikator in den Globalen Einstellungen. Fokussieren Sie auf höherwertige Handelsgeschäfte. Nutzen Sie mehrere gleichzeitige Händler für schnelleres Flotten-Leveln.

**Rangtitel oder Level sehen falsch aus:** Galaxy Trader nutzt eigene Management-Fertigkeits-Level (1–15) und Rangtitel. Diese sind getrennt von den Pilotensternen des Basisspiels. Lehrling umfasst Level 1–2, Kurier 3–5, Lieferant 6–8, Händler 9–11, Kaufmann 12–14, und Fernhändler ist nur Level 15.

**Kommandanten-Bonus funktioniert nicht:** Der Kommandanten-Bonus gilt nur, wenn ein Schiff Untergebener eines Kommandanten ist. Eigenständige Galaxy Trader-Schiffe haben keinen Kommandanten für den Bonus. Prüfen Sie, ob Ihre Flottenstruktur die korrekte Befehls-Hierarchie verwendet.

## Zusammenfassung

Piloten verdienen EP durch profitable Handelsgeschäfte und durchlaufen 15 Level. Die Ränge steigen vom Lehrling zum Fernhändler auf. Training ist bei Level 3, 6, 9 und 12 erforderlich. Level 15 ist nur durch Erfahrung. EP-Multiplikator und Kommandanten-Bonus lassen Sie den Fortschritt an Ihren Spielstil anpassen. Starten Sie Piloten in belebten Sektoren, verteilen Sie Ihre Flotte und lassen Sie das System den Rest erledigen.
