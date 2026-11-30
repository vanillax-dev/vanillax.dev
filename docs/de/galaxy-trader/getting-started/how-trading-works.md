---
title: "Wie Handel funktioniert"
lang: de
original_id: 49
translation_id: 12
original_url: "https://crapcode.dev/de/getting-started/how-trading-works.html"
exported: 2026-10-26
---

Diese Seite erklärt, was Ihre Schiffe im Hintergrund tun. Das hilft zu verstehen, warum ein Schiff wartet, eine bestimmte Route wählt oder untätig ist.

## Der Handelszyklus

Jedes Galaxy Trader-Schiff folgt demselben Ablauf:

1. Nach einem Handel suchen
2. Trade validieren
3. Trade reservieren
4. Trade ausführen (kaufen, fliegen, verkaufen)
5. Wiederholen

## Schritt 1: Trade finden

**Cache-Suche (schnell):** Zuerst prüft das Schiff den Handels-Cache gemeinsam mit Schiffen desselben Heimatsektors. Bei Treffer kann es fast sofort handeln.

**Live-Suche (Vollscan):** Wenn der Cache leer ist, führt das Schiff eine Live-Suche durch: scannt Stationen, matcht Angebote, bewertet nach Rentabilität.

**Fallback-Suche:** Bei leerem Cache und Live-Suche: entschärfte Preisfilter, kürzere Reichweite (ca. 2 Sprünge).

**Such-Planung:** Ein Scheduler verhindert, dass alle Schiffe gleichzeitig suchen (Performance).

## Wie Handels-Scoring funktioniert (MK3)

Wenn eine Live-Suche (oder Cache-Aktualisierung) viele Kauf-/Verkauf-Paare findet, wählt Galaxy Trader **nicht** einfach den höchsten Rohertrag. Jeder Kandidat wird gefiltert, bewertet und sortiert — so entscheidet sich, welche Route gewinnt.

### Schritt A — Gewinn-Schwellen

Vor dem Scoring müssen Trades Ihre Mindestwerte erfüllen ([Globale Einstellungen](../management/global-settings.md) — Gewinnschwelle skaliert mit Pilotenlevel und Laderaum):

- **Bruttogewinn** — (Verkaufspreis − Einkaufspreis) × Menge, für das größte mögliche Geschäft der Stationen.
- **Mindestgewinn** und **Mindest-ROI** — darunter verworfen.
- **Spielerpreise ignorieren** (MK3-Befehl) — ist der **Lieferant** eine eigene Station: Einkaufsseite im Scoring kostenlos, Mindestgewinn/ROI für dieses Paar entfallen, Verkauf an eigene Spielerstationen gesperrt (nur NPC-Käufer). **Deaktiviert NPC-zu-NPC nicht** — normale Markt-Paare konkurrieren weiter und können bei höherem Score gewinnen.

### Schritt B — Basis-Score

Verbleibende Paare erhalten einen **Handels-Score** aus Geld und Wegstrecke:

- **Distanz** — Sprünge von **Heimat** zur Einkaufsstation plus Einkauf zu Verkauf (blacklist-bewusst).
- **Formel (vereinfacht)** — Score ≈ Gewinn in Credits ÷ (1 + Distanz × Straffaktor).
- **Distanzstrafe** (MK3-Befehl, Standard 50 %) — **0 %** nur Gewinn, **50 %** ausgewogen, **100 %** stark nahe Routen.

Höherer Score = besser. Ein kleinerer, naher Deal kann einen größeren entfernten schlagen, wenn die Distanzstrafe hoch ist.

### Schritt C — Boni und Auswahl

- **Prioritätswaren** — gelistete Waren: Score-Multiplikator (**Prioritäts-Score %**, Standard 150 % = +50 %). Andere Waren können bei deutlich höherem Score trotzdem gewinnen.
- **Spielerstationen priorisieren** — wenn an: Routen, bei denen **entweder** Einkaufs- **oder** Verkaufsstation spielereigen ist, erhalten **2×** Score. Nur ein Schub, keine Garantie — der höchste End-Score gewinnt; ein stärkerer NPC-zu-NPC-Trade kann einen schwächeren Spielerstations-Trade schlagen.
- **Cache** — Einträge mit Heimat-Distanz gespeichert; beim Abruf **Neuberechnung ab Schiffsposition** (Schiff → Einkauf → Verkauf).
- **Finale Validierung** — globales **Ship Proximity Weight** bevorzugt leicht nähere Einkaufsstationen unter guten Kandidaten.

Der höchste Score, der Andocken, Reichweite, Reservierung und Angebote bestehen bleibt, wird versucht. Details: [MK3 Universumshändler](ship-order-settings/mk3-galaxytrader.md).

*MK1, MK2 und MK4 nutzen eigene Auswahlregeln — obiges gilt für MK3-Roaming-Handel.*

## Schritt 2: Trade validieren

Vor dem Ausführen prüft das Schiff: Sind beide Stationen erreichbar? Kann es andocken? Genug Laderraum? Sind die Angebote noch da? Ist der Trade von einem anderen reserviert?

## Schritt 3: Trade reservieren

Kurzlebige Reservierung (10 Sek.) signalisiert anderen Schiffen: Dieser Trade ist meiner.“ Danach übernimmt die Spiel-Kapazitätskoordination.

## Schritt 4: Trade ausführen

1. **Kaufen:** Zur Verkäuferstation fliegen, andocken, kaufen
2. **Verkaufen:** Zur Käuferstation fliegen, andocken, verkaufen

## Schritt 5: Nach dem Trade

EP-Vergebung, möglicher Cache-Eintrag, Gewinn-Statistik, Wartungsprüfung (Reparatur, Auffüllung), Zyklus startet neu.

## Isolierter Modus

Wenn alle Routen aus dem Sektor blockiert sind (Blacklist, feindliche Fraktionen), wechselt das Schiff in den **isolierten Modus**: Handel nur im aktuellen Sektor mit entschärften Preisen. Schiffsname zeigt „IS“ (Isolated).

## Warum handelt mein Schiff nicht?

- **Keine profitablen Routen:** Marktlage, Wartezeiten mit Cooldowns
- **Alle Trades reserviert:** Andere Flottenmitglieder haben sie beansprucht
- **Blacklist-Sektoren:** Bedrohungserkennung hat blockiert
- **Skill zu niedrig:** Neue Piloten haben nur 1–3 Sprünge Reichweite
- **Warten auf Such-Slot:** Scheduler beschäftigt
- **Min Spielergeld:** Guthaben unter Minimum

Nutzen Sie das [Diagnose-Werkzeug](../features/diagnose-tool.md) (Rechtsklick => GT Diagnose) für Details.

## MK1 Stationshändler-Ablauf

Der MK1-Stationshändler nutzt **nicht** die gemeinsame MK3-Handelsliste und **nicht** die Warteschlange für große Live-Suchen. Vereinfacht läuft es so in einer Dauerschleife:

- Befehl und Piloten-Reichweite werden berücksichtigt, bei Bedarf Reparatur und Nachschub.
- Ist **Rückkehr nach Hause zwischen den Zyklen** an und der Laderaum leer, fliegt das Schiff heim und dockt, bevor es das nächste Geschäft sucht; ist die Option aus, bleibt es draußen (früheres Verhalten).
- Ist **Station versorgen** an und es fehlt etwas Wichtiges (und die Station kann zahlen), kauft es das zuerst und liefert zu Ihrer Station.
- Sonst verkauft es Ihre Stationswaren an NPCs in Reichweite. **Fracht / Gewinn** steuert nur, *welche* Ware bevorzugt wird, wenn mehrere möglich sind.
- Ist **Mehrfachhandel zulassen** an, kann es mehrere Waren laden und in **einem Auftrag bis zu drei Verkäufe** machen, wenn ein einzelner Verkauf den Laderaum zu leer lassen würde für Ihr **Verkaufs-Frachtfüllungsziel**. Wenn **eine Ware** allein schon reicht, wird das bevorzugt. Die **Rückweg-Toleranz** begrenzt, wie weit die Käufer-Sektoren auf einer solchen Tour auseinanderliegen dürfen.

Wartet es mit Rückkehr nach Hause etwa eine Minute nutzlos an der Heimat, kann es einmal undocken, damit ein anderes Schiff andocken kann.

## Handels-Pipeline (Flussdiagramm)

Ist der **Illegale Routenfilter** an, wird die Route vor Annahme geprüft und vor jedem Sektorwechsel unterwegs erneut. Wird ein Sektor auf dem Weg illegal, bricht das Schiff ab und sucht neu.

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

## MK1 Stationshändler (Flussdiagramm)

```mermaid
flowchart TD
M0(["Nächster Auftrag"]) --> M0a{"Rückkehr nach Hause an Schiff leer nicht zu Hause?"}
M0a -->|Ja| M0b["Heim fliegen und docken"]
M0b --> M0
M0a -->|Nein| M1["Einstellungen und Wartung"]
M1 --> CL2{Restfracht an Bord?}
CL2 -->|Ja| CLS2[Restfracht verkaufen dann neu]
CLS2 --> M0
CL2 -->|Nein| M2{"Erst Station versorgen?"}
M2 -->|Ja| M3["Bei Spieler- oder NPC-Lieferanten kaufen und liefern"]
M3 --> M0
M2 -->|Nein| M4["NPC-Käufer suchen"]
M4 --> M5["Verkauf wählen Fracht oder Gewinn"]
M5 --> M6{"Mehrfachhandel an Laderaum zu leer?"}
M6 -->|Ja| M6a["Eine Ware reicht zuerst"]
M6a --> M6b["Oder bis 3 Verkäufe nahe Käufer"]
M6 -->|Nein| M7["Nur ein Verkauf"]
M6b --> M8{"Genug Ladung für die Tour?"}
M7 --> M8
M8 -->|Nein| M9["Warten neu versuchen"]
M9 --> M0
M8 -->|Ja| M10["Laden verkaufen fliegen"]
M10 --> M11["Pilot EP Logbuch"]
M11 --> M12{"Rückkehr nach Hause an?"}
M12 -->|Ja| M0b
M12 -->|Nein| M0
```
