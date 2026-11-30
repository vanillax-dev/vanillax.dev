---
title: "Schiffsbefehls-Einstellungen"
lang: de
original_id: 30
translation_id: 5
original_url: "https://crapcode.dev/de/getting-started/ship-order-settings.html"
exported: 2026-10-15
---

Diese Seite ist ein **allgemeiner Überblick** über alle **Galaxy-Trader**-Befehle, die Sie einem Schiff zuweisen können (Kategorie Handel, plus Bergbau wo angegeben). Die Befehle stehen **nach MK-Nummer**: MK1 bis MK4, danach **Galaxy Miner**. Pro Befehl nur eine Kurzbeschreibung — Standardwerte, Bereiche und Details stehen im verlinkten Artikel.

Die Vergleichstabelle hilft bei der Auswahl; den ausführlichen Artikel öffnen Sie für alle Einstellungen.

## Galaxy Trader MK1 — Stationshändler

Eine Spielerstation: Verkauf an NPCs in Reichweite, optional die Station auffüllen, optional **bei leerem Laderaum heimkehren und docken**, optional **mehrere Verkäufe in einer Tour**, wenn der Laderaum so besser gefüllt wird.

**Vollständige Dokumentation:** [Galaxy Trader MK1 — Befehlseinstellungen](mk1-station-trader.md)

## Galaxy Trader MK2 — Verteilungshändler

Ihr Netzwerk: Waren zu Zielstationen nach Lagerschwellen, oder Quellen leer lassen für **Auto-Source** (NPC-Marktkauf innerhalb **Lieferanten-Preisobergrenze**; seit **v0.15.14**).

**Vollständige Dokumentation:** [Galaxy Trader MK2 — Befehlseinstellungen](mk2-distribution-trader.md)

## Galaxy Trader MK3

Freier Markthändler: sucht profitable Kauf-/Verkauf-Paare, nutzt Flotten-Cache und terminierte Live-Suche, EP über Gewinn.

**Vollständige Dokumentation:** [Galaxy Trader MK3 — Befehlseinstellungen](mk3-galaxytrader.md)

### MK3-Fraktionen-Filter (Kommandanten)

Für Schiffe mit **Galaxy Trader MK3** *als Flottenkommandanten*: pro Schiff eine **Fraktionen-Blacklist** im Kontextmenü; Untergebene erben sie. Details: [MK3 Fraktionen-Filter](../../features/mk3-faction-filter.md).

- **Öffnen:** Rechtsklick Kommandant → Galaxy Trader → **MK3 Fraktionen-Blacklist**
- **Schiffsbenennung:** Optionales Präfix (z. B. „CB“) in [Globale Einstellungen](../../management/global-settings.md) → Schiffsbenennung → Custom-Blacklist-Tag.

## Galaxy Trader MK4 Versorgung

*Seit **v0.15.0** (seit **v0.16.5** als MK4 Versorgung).* Käufe am Markt für **eigene** Stationen: MK4-Cache + Live-Suche, Prioritätsregler für Lieferziele und Lieferanten, optionale Stations-Freigabe-/Sperrliste und Min. Stationsspeicher %.

**Vollständige Dokumentation:** [Galaxy Trader MK4 Versorgung — Befehlseinstellungen](mk4-supply-trader.md)

## Galaxy Miner

Bergbau-Befehl (Kategorie Bergbau): Abbau nach Stationsbedarf, Lieferung an Ihre Ziele, optional Überlaufverkauf.

**Vollständige Dokumentation:** [Galaxy Miner — Befehlseinstellungen](miner.md)

## Gemeinsame Befehlsoptionen

- **Autoskalierung** — Sprung-Regler nach Pflichttraining oder [Handelsakademie](../../features/trading-academy.md).
- **Leerlauf-Parken** — Nach wiederholten Fehlsuchen an Heimat parken (MK2, MK3, MK4, Miner).
- **Unzulässiger Routenfilter** — Bei illegalen Waren legale Route in jedem Sektor; auch im Flug.
- **Blockierte Stationen** — MK3 (Kauf/Verkauf), Galaxy Miner (nur Verkauf).

## Kontextmenü: Handelsakademie

Rechtsklick auf GT-Schiff → **Handelsakademie** (nur GT-EP-Modus). **Training abbrechen**, wenn das Schiff eingeschrieben, in der Warteschlange oder im Training ist. Details: [Handelsakademie](../../features/trading-academy.md).

## Welcher Befehl passt?

| Situation | Befehl |
|---|---|
| Eine Station: Absatz und optional Zulieferung | **MK1** |
| Viele eigene Stationen: Lager zwischen Quellen und Zielen ausgleichen | **MK2** |
| Allgemeiner Gewinnhandel in der Galaxie (NPC-Markt) | **MK3** |
| Eigene Werke/Stationen vom Markt beliefern (Cache + Live) | **MK4 Versorgung** *(v0.15.0+)* |
| Autonomer Abbau für Ihre Produktion | **Galaxy Miner** |

## Nachahmen (Untergebene)

Mit der X4-Zuweisung **Nachahmen** folgen Untergebene dem **Standardbefehl** des Kommandanten. Das gilt für **jeden Galaxy-Trader-Befehl** am Kommandanten — **MK1, MK2, MK3, MK4-Versorgung** und **Galaxy Miner** — nicht nur für MK3 oder MK4. Jeder Untergebene erhält denselben **Befehlstyp** wie der Kommandant und übernimmt dessen Parameter (Heimat, Listen, Distanzen, Warenregeln, Benachrichtigungen und die übrigen Einstellungen dieses Befehls).

**Einrichtung:** Gewünschten Galaxy-Trader-Befehl dem Kommandanten zuweisen → Schiffe als Untergebene mit **Nachahmen** zuweisen → sie führen den passenden Befehl mit vererbten Einstellungen aus.

**Stationszuweisung:** Schiffe, die einer Station **als Untergebener zugewiesen** sind (normale X4-Stationszuweisung), können Galaxy Trader ebenfalls nutzen. Der eingebaute **Untergebenen-Befehlszugriff** (Subordinate order access) schützt **alle** Galaxy-Trader-Befehle — **MK1, MK2, MK3, MK4-Versorgung** und **Galaxy Miner** — davor, in diesem Fall von der Standard-Handelsroutine des Spiels überschrieben zu werden. Das ist unabhängig von **Nachahmen** unter einem Schiffskommandanten; beides wird unterstützt.

## Fehlerbehebung in einer Minute

- **Keine Trades:** Stationsbesitz, MK2-Listen (Quellen/Ziele), Handelsregeln prüfen.
- **Zu wenige Trades:** Distanz erhöhen, Warenfilter lockern, Nachfrage an Zielen prüfen.
- **MK2 oszilliert:** Schwellen Min / Statisch / Max prüfen; bei Bidirektional gilt Min für die Station, die beliefert werden soll (auch auf der Quellenliste, wenn die Gegenrichtung greift). Standardwerte sind ein guter Start; Bidirektional aus für strikt Quelle→Ziel.
- **Immer noch blockiert:** [Diagnose-Werkzeug](../../features/diagnose-tool.md) am Schiff, dann [Fehlerbehebung](../../help/troubleshooting.md).
