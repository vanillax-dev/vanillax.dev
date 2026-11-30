---
title: "MK1 Stationshändler"
lang: de
original_id: 60
translation_id: 59
original_url: "https://crapcode.dev/de/getting-started/ship-order-settings/mk1-stationshändler.html"
exported: 2026-10-15
---

## Galaxy Trader MK1 — Stationshändler

Ein Händler nur für **eine Spielerstation**. Er durchstreift nicht die Galaxie nach zufälligem Gewinn: Er nutzt die **Verkaufsangebote der Heimatstation**, sucht **NPC-Käufer** in Reichweite und kann bei Bedarf **Zulieferungen** fahren, wenn Lager unter Ihrem Mindest-Prozent liegen.

MK1 sucht jedes Mal selbst nach passenden Geschäften (ohne die gemeinsame MK3-Handelsliste und ohne die große Warteschlange für Live-Suchen). Ist **Mehrfachhandel zulassen** an (Standard), kann das Schiff an Ihrer Station **mehrere Waren aufnehmen** und in **einem Auftrag bis zu drei Verkäufe** nacheinander erledigen, wenn das den Laderaum besser füllt als nur ein Verkauf. Wenn **eine Ware** allein schon Ihr **Verkaufs-Frachtfüllungsziel** erreicht, macht es meist genau das. Zusätzliche Käufer müssen auf der Karte nicht zu weit auseinanderliegen — das steuern Sie mit der **Rückweg-Toleranz**. Dieselbe Ware darf auch an mehrere Käufer gehen, wenn das passt. **Rückkehr nach Hause zwischen den Zyklen** (Standard aus) heißt: leerer Laderaum, dann zur Heimatstation fliegen und docken, bevor das nächste Geschäft gesucht wird; ausgeschaltet bleibt das Schiff draußen und arbeitet weiter vom letzten Ort — wie früher. Mehrere eigene Schiffe stören sich weniger beim selben NPC-Angebot.

Andere Galaxy-Trader-Befehle können Stationen mit aktivem MK1-Versorgungsmodus auslassen, wenn **MK1-versorgte Stationen ignorieren** dort eingeschaltet ist (MK3-Standard).

![order mk1](../../../../assets/images/galaxy-trader/order-mk1.png)

| Einstellung | Standard | Bereich | Beschreibung |
|---|---|---|---|
| Heimatstation | Keine (erforderlich) | Spielerstation | Die Station, der dieser Händler zugewiesen ist. Muss spielereigen sein. |
| Max. Verkaufentfernung | Fähigkeitsbasiert | 0–25 Sprünge | Wie weit das Schiff NPC-Käufer sucht. Begrenzt durch Pilotenfähigkeit. |
| Station versorgen | Aus | An/Aus | Wenn aktiv: Das Schiff kauft auch Ressourcen für die Heimatstation (nicht nur Verkauf). |
| Min. Stationslager % | 50 % | 10–90 % | Unter diesem Prozentsatz haben Versorgungsfahrten Priorität. Nur bei aktivierter Stationsversorgung relevant. |
| Illegale Waren erlauben | Aus | An/Aus | Ob Schmuggelware gehandelt wird. |
| Handelsregeln ignorieren | Aus | An/Aus | Umgeht Stations-Handelsbeschränkungen. |
| Warenfilter | Leer (auto) | Warenliste | Optionaler Filter. Leer lassen zum automatischen Verkauf aller Produkte. |
| Verkaufs-Frachtfüllungsziel | 90 % | 50–100 % | Frachtfüllung vor Verkaufsfahrt. |
| Fracht / Gewinn | Gewinn (2) | 1–2 (Fracht / Gewinn) | Legt fest, welches Stationsprodukt verkauft wird, wenn mehrere Trades möglich sind. **Fracht (1)** bevorzugt die Ware, mit der das Heimatstationslager relativ zum Ziel am stärksten gefüllt würde; bei Gleichstand entscheidet der Gewinn-Score. **Gewinn (2)** wählt den Trade mit dem besten Gewinn-Score (Standard). |
| Kauf-Frachtfüllungsziel | 80 % | 50–100 % | Ziel für Versorgungsfahrten. |
| Rückkehr nach Hause zwischen den Zyklen | Aus | An/Aus | Wenn an: Bei leerem Laderaum und ohne laufende Handelsaufträge fliegt das Schiff heim und dockt, dann sucht es das nächste Geschäft von der Heimat aus. Wenn aus: Es bleibt unterwegs und arbeitet vom aktuellen Ort weiter (früheres Verhalten). Wartet es etwa eine Minute nutzlos an der Heimat, kann es einmal undocken, damit ein anderes Schiff andocken kann, und versucht es danach erneut. |
| Mehrfachhandel zulassen | An | An/Aus | Wenn an: Bis zu **drei** Verkäufe in einem Auftrag möglich, wenn ein einzelner Verkauf den Laderaum zu leer lassen würde im Vergleich zu Ihrem **Verkaufs-Frachtfüllungsziel**. Wenn aus: immer nur ein Verkauf nacheinander. |
| Rückweg-Toleranz | 1 Sprung | 0–5 | Wie weit die **Sektoren der Käufer** auf einer Mehrfach-Verkaufsfahrt voneinander entfernt sein dürfen (zusätzliche Sprünge). Niedrige Werte: Käufer liegen näher beieinander; hohe Werte: weiter verstreut. Ändert nicht Ihre maximale Verkaufsreichweite — nur, wie weit die Käufer auf derselben Tour auseinanderliegen dürfen. |
| Logbucheinträge | An | An/Aus | Logbuchmeldungen pro Trade. |
| Benachrichtigungsstufe | 1 | 0–2 | 0=Ruhig, 1=Normal, 2=Ausführlich. |

**MK1 nutzen** für einen dedizierten Händler einer bestimmten Station. **MK3 nutzen** für allgemeinen autonomen Handel in der Galaxie.

### Versorgungsmodus kurz erklärt

- Ist **Station versorgen** an, prüft das Schiff, ob die Station mindestens eine Einheit einer benötigten Ressource bezahlen kann.
- Fällt eine Ressource unter **Min. Stationslager %**, hat Versorgung **Vorrang** vor normalem Produktverkauf.
- Gibt es keinen Verkauf, bleibt Versorgung aktiv und das Schiff kann die Runde erneut mit Versorgungsfokus ansetzen.

### Wenn nichts passiert

- Station zerstört, nicht mehr spielereigen, oder keine gültigen Angebote in Reichweite.
- Pilotenreichweite zu gering — piloten trainieren oder Wege kürzen.
- **Handelsregeln ignorieren** aus, obwohl ohne Partnerfilter kein Angebot sichtbar ist — nur aktivieren, wenn Sie die Folgen kennen.

### MK1 Schnelleinrichtung

**Typische Einsätze:** Fabriken mit stabilem Absatz; eine Station, die Verkauf und Einkauf mit einem Schiff abdecken soll; frühe bis mittlere Spielphase ohne MK3-Mikromanagement.

1. **Galaxy Trader MK1** einem Schiff zuweisen.
2. **Heimatstation** setzen (muss spielereigen sein).
3. **Max. Verkaufentfernung** setzen.
4. **Station versorgen** bei Bedarf aktivieren.
5. Mit **Fracht / Gewinn** steuern Sie, ob Verkäufe eher das Stationslager entlasten sollen (Fracht) oder der beste Gewinn zählt (Gewinn, Standard).
6. Sonst vorerst auf Standard belassen.

```mermaid
flowchart TD
A[Nächster Auftrag] --> B[Einstellungen Autoskalierung begrenzt Reichweite]
B --> C[Reparatur und Auffüllen]
C --> CL{Restfracht an Bord?}
CL -->|Ja| CLS[Restfracht verkaufen dann neu]
CLS --> A
CL -->|Nein| RH{Rückkehr nach Hause an Schiff leer nicht zu Hause?}
RH -->|Ja| RHD[Heim fliegen und docken]
RHD --> A
RH -->|Nein| E{Station braucht Versorgung und kann zahlen?}
E -->|Ja| F[Bei Spieler- oder NPC-Lieferanten kaufen und liefern]
F --> A
E -->|Nein| I[NPC-Käufer in Reichweite]
I --> J[Fracht oder Gewinn Priorität]
J --> MT{Mehrfachhandel an Laderaum zu leer?}
MT -->|Ja| MT1[Eine Ware füllt zuerst]
MT1 --> MT2[Oder bis 3 Verkäufe Rückweg-Toleranz]
MT -->|Nein| K[Nur ein Verkauf]
MT2 --> K
K --> L{Genug Ladung für Tour?}
L -->|Nein| W[Warten neu versuchen]
W --> IP{Idle Parking an wiederholt kein Job?}
IP -->|Ja| PARK[An Heimat parken]
PARK --> A
IP -->|Nein| A
L -->|Ja| M[Laden verkaufen fliegen Routenfilter wenn an]
M --> X[Pilot EP Logbuch]
X --> Z{Rückkehr nach Hause an?}
Z -->|Ja| RHD
Z -->|Nein| A
```
