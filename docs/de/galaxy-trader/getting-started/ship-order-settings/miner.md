---
title: "Schürfer"
lang: de
original_id: 68
translation_id: 67
original_url: "https://crapcode.dev/de/getting-started/ship-order-settings/schürfer.html"
exported: 2026-10-26
---

## Galaxy Miner

Autonomer Mining-Befehl: Ressource wählen, Feld anfliegen, abbauen, an Stationen mit Bedarf liefern. Piloten sammeln **EP wie Galaxy-Trader-Händler**. Setzen Sie **Heimatposition** (Sektor) und/oder **Heimatstation** — mindestens eines ist nötig. War beim Zuweisen beides leer, kann der aktuelle Sektor als Heimat gesetzt werden.

**Station zuweisen** (Standard an) macht das Schiff zum Mining-Untergebenen der Heimatstation. **Stationsliste** für feste Lieferziele. **Abbauen bis %** (seit v1.0.1; vorher Überlauf-Schwelle %) ist der Füllstand, ab dem der Miner eine Ware für Heimatstation und Zielstationen nicht mehr abbaut.

Ist eine **Heimatstation** gesetzt, gelten Abbau- und Verkaufsreichweiten vom Sektor dieser Station. Nur **Heimatposition** definiert den Anker ohne Station.

### Nachfrage zuerst prüfen — Lieferung vs. Lagerung

**Nachfrage zuerst prüfen** an (Standard): Abnehmer vor Feldwahl, Bedarfsscoring, Warten wenn niemand annimmt.

**Aus:** Abbau aus dem **Ressourcenkorb** ohne Nachfrageprüfung, Lagern bis ein Abnehmer da ist, Vollraum-Standby wenn Überlauf aus. Empfohlen für reine Einzel-Ressourcen-Flotten.

| Einstellung | Standard | Bereich | Beschreibung |
|---|---|---|---|
| Heimatstation | Keine | Station | Lieferziel; mit Heimatposition gelten Reichweiten vom Stationssektor. |
| Heimatposition | Keine | Sektor | Betriebssektor ohne Heimatstation. |
| Ressourcenkorb | Schiffs-Warenkorb | Warenliste | Abbaubare Waren. |
| Stationsliste | Leer | Stationsliste | Feste Lieferziele. |
| Blockierte Stationen | Leer | Stationsliste | Von **Verkauf**-Lieferungen ausgeschlossen. |
| Abbauen bis % | 90 | 70–100 % | Seit v1.0.1 (vorher Überlauf-Schwelle %). Beendet den Abbau einer Ware für Heimatstation und Zielstationen, sobald der Lagerbestand diesen Prozentsatz erreicht, einschließlich Fracht, die andere Miner bereits bringen. Ladung an Bord wird weiter verkauft, solange ein Kaufangebot besteht. |
| Überlaufverkauf an Andere | Aus | An/Aus | Wenn Heimatstation und Zielstationen diese Ware nicht kaufen, Verkauf an andere Stationen in Reichweite. **Nur Spielerstationen** beschränkt diese Suche auf eigene Stationen. Respektiert **Illegale Waren erlauben**. |
| Nachfrage zuerst prüfen | An | An/Aus | An = Bedarf vor Abbau. Aus = Lagern bis Abnehmer. |
| Station zuweisen | An | An/Aus | Als Miner-Untergebener der Heimatstation. |
| Nur Spielerstationen | Aus | An/Aus | Nur spielereigene Lieferziele. |
| Illegale Waren erlauben | Aus | An/Aus | Contraband bei Überlauf/Verkauf. |
| Unzulässiger Routenfilter | Aus | An/Aus | Mit illegalen Waren: nur legal in allen Sektoren der Route; auch während des Flugs. |
| Nur Heimatsektor | Aus | An/Aus | Begrenzt den Abbau auf den Heimatsektor. Der Verkauf nutzt **Maximale Verkaufsdistanz**. Bei 0 deckt der Verkauf den Heimat-Cluster ab. |
| Leerlauf-Parken | Aus | An/Aus | Nach wiederholten Fehlsuchen an Heimat parken (Abdocken nach 60 s). |
| Autoskalierung | Aus | An/Aus | Nach Training/Akademie Sprung-Regler auf Piloten-Maximum; 0 wird Stufen-Maximum. |
| Physischer Lager-Abbruch % | 20 | 0–100% | Ab Pilotenstufe 6: Abbau der Ware stoppen, wenn physischer Stationsbestand plus Flottenfracht diesen Prozentsatz übersteigen würde. Live-Frachtzählung. 0 = aus. Aus im Lager-Modus (Nachfrage zuerst aus). |
| Abbau-Drohnen kaufen | 5 | 0 – Einheitenkapazität | Collector-Drohnen nur bei **Null** des Typs. 0 = manuell. |
| Max. Abbauentfernung | 0 | 0–25 Sprünge | 0 = nur Heimat-/Aktueller Sektor. |
| Max. Verkaufentfernung | 0 | 0–25 Sprünge | 0 = nur Heimat-/Aktueller Sektor. |
| Logbuch-Einträge | An | An/Aus | Meldungen bei Verkauf/Lieferung in der Warteschlange. |
| Meldungsstufe | 1 | 0–2 | 0=Leise, 1=Normal, 2=Ausführlich. |

Global: **Ressourcen-Sonden-Scan nach Pilotenlevel skalieren** in den [Globalen Einstellungen](../../management/global-settings.md) (Standard aus). **Auto-Sonden** entfällt — manuell eingesetzte Sonden helfen weiter bei Erkundungsscan.

### Wenn das Schiff untätig ist oder falsch wandert

- Keine Heimat gesetzt — **Heimatposition** und/oder **Heimatstation** konfigurieren.
- Nachfrage zuerst: keine Abnehmer in Reichweite — Verkaufsdistanz erhöhen oder Überlauf aktivieren.
- Gemischte Fracht bei Nachfrage zuerst — blockierte Ware an Primärzielen wird per **Überlaufverkauf abgearbeitet**, bevor der Abbau für die gewählte Ware weitergeht.
- Lager-Modus: voller Laderaum ohne Überlauf — Überlaufverkauf an oder auf Nachfrage warten.
- **Nur Heimatsektor** hält den Abbau im Heimatsektor. Der Verkauf folgt weiter **Maximale Verkaufsdistanz**, und 0 deckt den Heimat-Cluster ab.
- Fehlende Abbau-Drohnen auf Großschiffen — **Abbau-Drohnen kaufen** setzen oder manuell nachfüllen.

### Ablauf (Diagramm)

```mermaid
flowchart TD
X1[Nächster Mining-Zyklus] --> X1a{Heimatposition oder Station gesetzt?}
X1a -->|Nein| ERR[Warten Heimat konfigurieren]
ERR --> X1
X1a -->|Ja| X2[Wartung Drohnen Training Autoskalierung]
X2 --> FULL{Laderaum fasst keine weitere Einheit?}
FULL -->|Ja| SELL[Ladung an Bord verkaufen]
SELL -->|Verkauft| X11
SELL -->|Kein Käufer| WAITSELL[Warten und Verkauf erneut versuchen]
WAITSELL --> X1
FULL -->|Nein| X2a{Nachfrage zuerst prüfen an?}
X2a -->|Ja| X3[Lieferziele wer braucht Erz in Reichweite]
X2a -->|Nein| X4[Ressourcenkorb Lager ohne Nachfrage-Score]
X3 --> X5[Bedarf bewerten Waren zuordnen]
X4 --> X6
X5 --> X6{Abbaufeld in Abbau-Reichweite?}
X6 -->|Nein| X10{Idle Parking an wiederholt kein Feld?}
X10 -->|Ja| PARK[An Heimat parken]
PARK --> X1
X10 -->|Nein| WAIT[Warten neu prüfen]
WAIT --> X2a
X6 -->|Ja| X8[Abbauen. Nur Heimatsektor bleibt im Heimatsektor]
X8 --> PS{Physischer Lager-Abbruch überschritten?}
PS -->|Ja| SW[Verkaufen oder Ware wechseln]
SW --> X2a
PS -->|Nein| X9{Laderaum voll Nachfrage aus kein Überlauf?}
X9 -->|Ja| STBY[Voller Laderaum Standby Meldung]
STBY --> X2a
X9 -->|Nein| X7[An Heimat und Ziele verkaufen solange die kaufen. Andere Stationen nur wenn keine kauft und Überlauf an ist]
X7 --> X11[EP sammeln]
X11 --> X1
```

### Kurz-Setup

1. **Galaxy Miner** zuweisen.
2. **Heimatstation** und/oder **Heimatposition**.
3. Reichweiten oder **Autoskalierung**.
4. Optional **Ressourcenkorb**.
5. Überlauf oder **Nachfrage zuerst prüfen** aus für Lager-Flotten.
