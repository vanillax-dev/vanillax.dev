---
title: "MK3 Universumshändler"
lang: de
original_id: 64
translation_id: 63
original_url: "https://crapcode.dev/de/getting-started/ship-order-settings/mk3-universumshändler.html"
exported: 2026-10-15
---

## Galaxy Trader MK3

Der Hauptbefehl für den **freien autonomen Händler**. Das Schiff sucht selbstständig profitable Kauf-/Verkauf-Paare, erstellt normale Handelsaufträge und sammelt **EP über Gewinn**. Die Sprungreichweite hängt von der Pilotenstufe ab (sofern Sie nicht globale XP-Optionen anders setzen).

Im Vergleich zu **MK1** (eine Heimatstation) und **MK2** (eigene Quell- und Ziellisten) optimiert MK3 **Marktgewinn**. Dazu gehören der Flotten-**Handels-Cache** (pro Heimatsektor), **Live-Suche** bei Cache-Miss, optional **Fallback** mit gelockerten Filtern und ein **Scheduler**, damit viele Schiffe die Simulation nicht gleichzeitig vollständig scannen.

### Ablauf pro Handelszyklus

- **Suche:** Zuerst schneller Cache-Treffer; sonst ein Live-Suchfenster, erreichbare Räume von der **Heimat** aus, Angebote einlesen, Trades bewerten (Distanzstrafe, Prioritätswaren, optionaler Bonus für eigene Stationen).
- **Prüfung:** Andocken, Blacklists, Handelsregeln (falls nicht ignoriert), Flotten-Reservierungen, Bedrohungsrouting wo vorgesehen.
- **Ausführung:** Kaufen, fliegen, verkaufen. Nach einem abgeschlossenen Handel sucht das Schiff sofort den nächsten. Es wartet zwischen den Versuchen, wenn eine Suche nichts findet oder ein Handel nicht fertig wird. Danach gemeinsame Daten aktualisieren, optional Logbuch, Wartung bei Bedarf.

Überblick Cache/Live/Fallback, isolierter Modus und Scheduler: [Wie Handel funktioniert](../how-trading-works.md).

| Einstellung | Standard | Bereich | Beschreibung |
|---|---|---|---|
| Heimatbasis | Aktueller Sektor | Sektor oder Station | Von wo aus der Händler operiert. Bestimmt, welche Handelsrouten in Reichweite sind. |
| Max. Kaufentfernung | Fähigkeitsbasiert | 0–25 Sprünge | Wie weit das Schiff fährt, um Waren zu kaufen. Begrenzt durch Piloten-Management-Fähigkeit. |
| Max. Verkaufentfernung | Fähigkeitsbasiert | 0–25 Sprünge | Wie weit das Schiff fährt, um Waren zu verkaufen. Begrenzt durch Piloten-Management-Fähigkeit. |
| Illegale Waren erlauben | Aus | An/Aus | Ob das Schiff Schmuggelware und illegale Güter handelt. |
| Illegaler Routenfilter | Aus | An/Aus | Bei aktiviertem „Illegale Waren erlauben“: Nur illegale Trades auf Routen, wo die Ware in allen Sektoren des Sprungpfads legal ist. Vor Annahme und vor jedem Sektorwechsel unterwegs. |
| Blockierte Stationen | Leer | Stationsliste | Von MK3-Kauf- und Verkaufshandel ausgeschlossen. |
| Leerlauf-Parken | Aus | An/Aus | Nach wiederholten Fehlsuchen mit leerem Laderaum an Heimatstation oder Heimatsektor parken. |
| Autoskalierung | Aus | An/Aus | Nach Pflichttraining oder [Handelsakademie](../../features/trading-academy.md) werden **Max. Kaufentfernung** und **Max. Verkaufentfernung** auf das Stufen-Maximum gesetzt. Beim Einschalten oder Pilotenwechsel ebenfalls (nicht allein durch passives Handels-EP). Keine Wirkung bei **Nur Vanilla-EP** in den Globalen Einstellungen. |
| Träger/Aux-Schiffe ignorieren | Aus | An/Aus | Schließt Träger und Hilfsschiffe vom Handel aus. |
| Baulager ignorieren | Aus | An/Aus | Schließt Baulager-Ziele vom Handel aus. |
| Handelsregeln ignorieren | Aus | An/Aus | Umgeht Stations-Handelsbeschränkungen bei der Angebotssuche. Mit Vorsicht nutzen. |
| MK1-versorgte Stationen ignorieren | An | An/Aus | Überspringt Spielerstationen mit MK1 Station Trader im Versorgungsmodus. Verhindert Konkurrenz unter Ihren Händlern. |
| Spielerpreise ignorieren | Aus | An/Aus | Lenkt Abverkauf von eigenen Stationen — **kein** hartes „nur von Spielerstationen kaufen". Wenn an: (1) das Schiff **verkauft nicht an Ihre Spielerstationen** (nur NPC-Käufer); (2) ist der **Lieferant** Ihre Station, gilt die Einkaufsseite im Scoring als kostenlos und Mindestgewinn/ROI entfallen für dieses Paar — NPC-Verkaufspreise zählen als Einnahme; (3) eigene Verkaufsangebote bleiben in der Suche. **NPC-zu-NPC-Trades laufen normal weiter** und können bei höherem Score gewinnen. Erzwingt nicht jeden Lauf aus eigenem Überschuss. |
| Logbucheinträge | An | An/Aus | Aktiviert Logbucheinträge pro Trade mit immersiven Pilotenmeldungen. |
| Auto-Waren | An | An/Aus | Wählt automatisch profitable Waren. Ausschalten für manuellen Warenkorb. |
| Warenkorb | Leer | Warenliste | Manuelle Warenauswahl. Nur bei ausgeschaltetem Auto-Waren. Das Schiff handelt nur die hier angegebenen Waren. |
| Prioritätswaren (0.11.3) | Leer | Warenliste | Waren, die beim Handel einen Score-Bonus erhalten. Prioritätswaren werden bevorzugt, wenn beide profitabel sind. |
| Prioritäts-Score % (0.11.3) | 150 % | 125–300 % (Schritt 25) | Score-Multiplikator für Prioritätswaren. Bei 150 % erhalten Prioritätswaren 50 % höheren Handels-Score. |
| Sektor-Whitelist | Leer | Sektorliste | Diese Sektoren sind immer erlaubt, auch wenn von Bedrohungs-Intelligence gesperrt. |
| Distanzstrafe | 50 % | 0–100 % | Wie stark Entfernung die Handelsbewertung beeinflusst. 0 % ignoriert Distanz. 50 % ist ausgewogen. 100 % bevorzugt nahe Trades. |
| Benachrichtigungsstufe | 1 (Normal) | 0–2 | 0=Ruhig, 1=Normal, 2=Detaillierte Meldungen pro Schiff. |
| Laderaum-Füllziel % | 0 % (aus) | 0–100 % (Schritt 5) | Mindest-Frachtfüllung für einen Trade. **0 = deaktiviert** (jede Menge akzeptieren). Höhere Werte überspringen kleine Ladungen. Schiffe mit 0 ziehen die Cache-Untergrenze der Flotte nicht nach unten. |
| Spielerstationen priorisieren | Aus | An/Aus | Score-Bonus für Imperiumsversorgung — **kein** Garantie-Sieg für eigene Stationen. Wenn an: Routen, bei denen **entweder** die Einkaufs- **oder** die Verkaufsstation spielereigen ist, erhalten **2× Handels-Score**. Alle Kandidaten werden weiter bewertet; ein deutlich besserer NPC-zu-NPC-Trade kann trotzdem gewinnen. Spielereigene Lieferanten werden beim Paaren zuerst geprüft. Kombinierbar mit **Spielerpreise ignorieren** für wettbewerbsfähigere Abverkaufs-Routen. |

### Praxistipps

- **Heimatbasis:** Der Heimat**sektor** bestimmt den gemeinsamen **Cache** mit anderen Schiffen. Gleicher Heimatsektor = ein Cache; unterschiedliche Heimaten verteilen die Flotte auf Märkte.
- **Kauf- vs. Verkaufsreichweite:** Niedrige **Max. Verkauf** hält Lieferungen lokal; hohe **Max. Kauf** erlaubt günstige Einkäufe weit weg. Neue Piloten haben zunächst nur wenige Sprünge.
- **Spielerpreise ignorieren vs. NPC-Runs:** **Nicht** „nur von meinen Stationen kaufen". Eigene Lieferanten-Abverkäufe werden im Scoring attraktiver (Einkauf = 0, nur NPC-Käufer), aber **NPC-zu-NPC bleibt möglich**. Gewinnt der Markt-Score, fährt das Schiff Markt.
- **Spielerstationen priorisieren:** **2× Score-Schub**, wenn eine Station Ihnen gehört — keine erzwungene Route. An für Imperiumsversorgung, aus für reinen Credit-Fokus.
- **Warensteuerung:** **Automatische Waren** aus und **Warenkorb** für Spezialschiffe. **Prioritätswaren** lenken die Bewertung, sperren andere profitable Waren aber nicht hart.
- **Bedrohung:** Wenn Sektoren gemieden werden, Blacklist/Threat prüfen; **Sektor-Whitelist** erlaubt definierte Ausnahmen.

### Wenn das Schiff kaum handelt

- Keine profitable Schleife in der Reichweite oder **Min. Spielergeld** / Geld-Obergrenze blockiert Suchen (siehe Globale Einstellungen).
- Pilot noch bei 1–3 Sprüngen — Wirtschaft näher an der Heimat oder Training.
- Scheduler: andere Schiffe nutzen Live-Suchfenster — kurz warten oder Performance-Limits anpassen.
- **GT Diagnose** am Schiff zeigt eine konkrete Ursache.

### MK3-Ablauf (Diagramm)

*Dieser Ablauf entspricht der Mod-Implementierung: Flotten-Scheduler und Semaphore, Cache-dann-Live-Pipeline, Preisbänder für isolierten und Fallback-Handel, MK3-Fraktionsfilter, Prüfung je Trade (inkl. Illegaler Routenfilter), Abbruch unterwegs bei gesperrter Route, Flotten-Reservierung, Idle Parking bei wiederholt fehlender Arbeit und normale X4-Handelsaufträge.*

*Das Diagramm steht direkt auf dieser Seite (Mermaid unten).*

```mermaid
flowchart TD
ML[Hauptschleife] --> P0[Autoskalierung kann Kauf und Verkauf anpassen]
P0 --> MN[Wartung und Training]
MN --> RG{Schiff in GT registriert?}
RG -->|Nein| RGW[Kurz warten] --> RG
RG -->|Ja| CB{Fracht an Bord?}
CB -->|Ja| FS[Find_Sell nur Fracht verkaufen]
CB -->|Nein| EG{Geld über Mindestbetrag mit Puffer?}
EG -->|Nein| BACK[Pause kein Budget]
EG -->|Ja| GX{Globales Geld-Limit blockiert Flotte?}
GX -->|Ja| BACK
GX -->|Nein| PRW[Optionale ms-Warte auf TradeFound]
PRW --> SRQ[Search_Request an MD-Scheduler]
FS --> WAIT[Bis 60s warten unterbrechbar]
SRQ --> WAIT
WAIT -->|Search_Go| PIPE[Such-Pipeline Semaphore-Freigabe]
WAIT -->|Trade_Found| TFD[trade_found Prüfung]
WAIT -->|No_Trade_Found| BL{Schiff in gesperrtem Sektor?}
BL -->|Ja| ESC[Flucht Richtung Heimat Whitelist]
BL -->|Nein| BACK
WAIT -->|Search_InProgress| WAIT
WAIT -->|Search_Reset| ML
WAIT -->|Timeout| ABORT[Search_Abort Slot freigeben] --> BACK
PIPE --> PH{Scheduler nur Cache-Phase?}
PH -->|Ja| C1[Cache-Bibliothek] --> SD0[Search_Done an MD] --> WAIT
PH -->|Nein| PV[Prioritätswaren geändert Cache leeren]
PV --> CA{Cache-Treffer Heimatsektor?}
CA -->|Ja| FF0[MK3-Fraktionsfilter]
CA -->|Nein| PF[Pfadfindung mit Blacklist]
PF --> LS[Live-Angebote erreichbarer Raum]
LS --> BD[Preisgrenzen normal isoliert Fallback]
BD --> MOD{Nur Verkauf oder Kauf-Verkauf?}
MOD -->|Nur Verkauf| SC[Käufer-Angebote für Fracht]
MOD -->|Kauf-Verkauf| MT[Angebote matchen Score]
SC --> HX{Kandidaten?}
MT --> HX
HX -->|Ja| CW[Gemeinsamen Cache schreiben]
HX -->|Nein| FB{Fallback erlaubt?}
FB -->|Ja| FLB[Fallback-Suche gelockert]
FLB --> HY{Gefunden?}
HY -->|Ja| FF0
HY -->|Nein| AB2[Search_Abort] --> BACK
FB -->|Nein| AB2
CW --> FF0
FF0 --> SD1[Search_Done mit Trade-Liste] --> WAIT
TFD --> FM{Schnellcheck Geld OK?}
FM -->|Nein| BACK
FM -->|Ja| LD[Liste aus Signal oder Puffer]
LD --> PR[Prioritätswaren nach vorn]
PR --> VA[Pro Trade Andocken Weg Gewinn illegale Route Reservierung]
VA -->|Alle scheitern| BACK
VA -->|Einer OK| RV[Flotten-Reservierung kurz]
RV --> TR[Vanilla-Handelsaufträge]
TR --> RT{Illegaler Routenfilter Sektorwechsel Abbruch?}
RT -->|Ja| ML
RT -->|Nein| UR[Reservierung aufheben]
UR --> AT[EP Gewinn Cache dann sofort neue Suche]
AT --> ML
BACK --> IP{Idle Parking an?}
IP -->|Ja| PARK[An Heimat parken]
PARK --> ML
IP -->|Nein| ML
ESC --> ML
```

### MK3 Fraktionen-Filter

Für **MK3-Flottenkommandanten** (Schiffe mit Galaxy Trader MK3 und zugewiesenen Untergebenen) steht pro Schiff eine **Fraktionen-Blacklist** im Kontextmenü bereit. Siehe [MK3 Fraktionen-Filter](../../features/mk3-faction-filter.md) für die vollständige Dokumentation.

- **Öffnen:** Rechtsklick auf das Kommandantenschiff → Galaxy Trader → **MK3 Fraktionen-Blacklist**
- **Wirkung:** Sie können den Handel mit bestimmten Fraktionen sperren. Das Schiff und seine Untergebenen kaufen dann weder bei noch verkaufen sie an Stationen gesperrter Fraktionen. Praktisch, wenn Sie z. B. keine Geschäfte mit einer Fraktion machen wollen, mit der Sie im Krieg sind, oder eine Fraktion bewusst meiden möchten.
- **Vererbung:** Untergebene übernehmen die Fraktionen-Blacklist des Kommandanten. Änderungen gelten für die gesamte Flotte.
- **Schiffsbenennung:** Schiffe mit eigener Fraktions-Blacklist können ein Namenspräfix (z. B. „CB“) anzeigen. Konfigurieren Sie dies unter [Globale Einstellungen](../../management/global-settings.md) → Schiffsbenennung → Custom-Blacklist-Tag.
