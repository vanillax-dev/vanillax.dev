---
title: "MK4 Versorgungshändler"
lang: de
original_id: 66
translation_id: 65
original_url: "https://crapcode.dev/de/getting-started/ship-order-settings/mk4-versorgungshändler.html"
exported: 2026-10-15
---

## Galaxy Trader MK4 Versorgung

*Seit **v0.15.0** (seit **v0.16.5** als **MK4 Versorgung** benannt; ältere Spielstände mit der Zwischen-ID MK4-2 wandeln den Befehl automatisch um).*

**Galaxy Trader MK4 Versorgung** ist der Befehl fürs **„meine Werke mit Material versorgen“**. Das Schiff sucht NPC- und Spieler-**Verkaufsangebote**, die zu dem passen, was **Ihre** Stationen brauchen, kauft ein und liefert — mit eigenem **MK4-Handels-Cache** plus Live-Suche, ausgelegt auf **Versorgungsdringlichkeit** (Bedarf und Entfernung), nicht auf allgemeinen Marktgewinn.

Zwei Sprung-Grenzen: **Abdeckungsentfernung** = wie weit von der Heimat nach *Bedarf* gesucht wird. **Kauf-Distanz** = wie weit für den *Einkauf* geflogen werden darf. Anders als **MK2** gibt es keine festen Quell-/Ziellisten. Mit **MK1-versorgte Stationen ignorieren** (Standard an) vermeiden Sie Doppelarbeit.

Ist der Lieferant **spielereigen** und der Kunde ebenfalls (Station oder Bau-Lager), laufen Abholung und Lieferung als **freie** interne Transfers — kein Geldabzug und kein Ziel-Guthaben nötig. Einkauf bei **NPC**-Lieferanten bleibt ein normaler bezahlter Kauf.

### Lieferziel-Prioritäten

Vier Regler (0–10) legen fest, *welche Zieltypen* am wichtigsten sind. **0 = dieser Zieltyp ist aus.** Sind alle vier 0, wartet das Schiff ohne Suche.

| Regler | Standard | Was erfasst wird |
|---|---|---|
| **Build-Speicher-Priorität** | 10 | Bau-Lager an Spielerstationen (und Heimat-Bau-Lager wenn relevant). |
| **Stations-Priorität** | 8 | Normale Spieler-Fabriken, Hubs und Handelsstationen. |
| **Hilfsschiff-Priorität** | 0 | Spielereigene Hilfsschiffe mit Versorgungsbedarf. |
| **Träger-Priorität** | 0 | Spielereigene Träger mit Versorgungsbedarf. |

Höhere Werte verstärken die Dringlichkeit dieses Zieltyps (10 = stärkste Gewichtung). Beispiel: nur Fabriken — Stations 10, Rest 0; nur HQ-Bauprojekte — Build-Speicher 10, Stations 0.

### Lieferanten-Prioritäten (ersetzt An/Aus-Kauf-Schalter)

**Spieler-Lieferantenpriorität** und **Fraktions-Lieferantenpriorität** sind Regler 0–10. **0 schließt** diese Lieferantenseite aus. Standard 5/5 — beide Seiten konkurrieren fair; einen Regler erhöhen, um eigene Stationen vs. NPC-Markt zu bevorzugen.

| Einstellung | Standard | Bereich | Beschreibung |
|---|---|---|---|
| Heimat | Aktueller Sektor | Sektor oder Station | Anker für Versorgungsläufe. |
| Zur Heimatstation zuweisen | An | An/Aus | Bei Stations-Heimat: Schiff als Handelsuntergebener zuweisen. |
| Abdeckungsentfernung | Fähigkeitsbasiert | 1–25 Sprünge | Wie weit von der Heimat Stationen mit **Bedarf** einbezogen werden. |
| Kauf-Distanz (Einkauf) | Fähigkeitsbasiert | 1–25 Sprünge | Wie weit für den **Einkauf** geflogen werden darf. |
| Nur Heimat beliefern | Aus | An/Aus | **An** = streng Heimatbezug inkl. Heimat-Bau-Lager. **Aus** = auch andere Spielerstationen in der Abdeckung nach Dringlichkeit. |
| Spieler-Lieferantenpriorität | 5 | 0–10 | 0 = kein Einkauf bei Spieler-Lieferanten. 1–10 = Präferenz vs. Fraktions-Lieferanten. |
| Fraktions-Lieferantenpriorität | 5 | 0–10 | 0 = kein Einkauf bei NPC/Fraktion. 1–10 = Präferenz vs. Spieler-Lieferanten. |
| Build-Speicher-Priorität | 10 | 0–10 | Dringlichkeit für Bau-Lager. 0 = Bau-Lager ignorieren. |
| Stations-Priorität | 8 | 0–10 | Dringlichkeit für Spielerstationen. |
| Hilfsschiff-Priorität | 0 | 0–10 | Dringlichkeit für Hilfsschiffe. 0 = ignorieren. |
| Träger-Priorität | 0 | 0–10 | Dringlichkeit für Träger. 0 = ignorieren. |
| Ressourcen einbeziehen | An | An/Aus | Roh-Einsatzstoffe. Siehe [Warenkategorien](#waren-kategorien). |
| Zwischenprodukte einbeziehen | An | An/Aus | Fabrikprodukte und Zwischenprodukte. Siehe [Warenkategorien](#waren-kategorien). |
| Handelswaren einbeziehen | An | An/Aus | Handelswaren-Liste der Station. Siehe [Warenkategorien](#waren-kategorien). |
| Auto-Waren | An | An/Aus | Automatische Warenauswahl (vs. Warenkorb). |
| Warenkorb | Leer | Warenliste | Optionale manuelle Einschränkung. |
| Prioritäts-Waren | Leer | Warenliste | Waren, die bei ähnlich guten Deals bevorzugt werden. |
| Prioritätswaren-Bonus | 1 | 1–10 | 1 = kein Extra-Score. 2–10 = Bonus, wenn die Ware in der Prioritätsliste steht (zusätzlich zu Klassen-Priorität). |
| Max. Trades pro Zyklus | 3 | 1–3 | Obergrenze für **Kaufen → Liefern**-Schritte pro Auftrag. |
| Rückwärts-Toleranz | 1 | 0–5 | Zusätzliche Sprünge bei mehreren Verkäufern auf einer Tour. |
| Min. Frachtnutzung % | 80 | 10–100 | Zielfüllung vor weiterem Einkauf — nur wenn **Mindest-Fracht-Regel** **an** (Standard aus). |
| Kleine Zielauffüllungen erlauben | An | An/Aus | Wenn **Min. genutzte Fracht** aktiv ist: zusätzliche Multitrade-Beine unterhalb der Ein-Drittel-Volumengrenze zulassen, wenn sie die verbleibende Zielnachfrage vollständig decken. |
| Min. Stationsspeicher % | 100 | 5–100 (Schritt 5) | Versorgt **Stationen** nur, solange die Warenfüllung unter diesem Wert liegt. **100 = aus** (Standard). Gilt nicht für Bau-Lager oder Hilfsschiffe. Stationen ganz ausschließen: **Stations-Priorität** auf 0. |
| Stations-Freigabeliste | Leer | Stationsliste | Optionale Erlaubnisliste. Spielerstationen hier: Kunde und Lieferant; NPC-Stationen: nur Lieferant. Keine Spielerstation = alle Kunden erlaubt; keine NPC-Station = alle Lieferanten erlaubt. |
| Stations-Sperrliste | Leer | Stationsliste | Optionale Sperrliste. Spielerstationen hier: als Kunde und Lieferant gesperrt; NPC nur als Lieferant. Kunden-Sperren aktiv, wenn mind. eine Spielerstation eingetragen; Lieferanten-Sperren, wenn mind. eine Station (Spieler oder NPC) gelistet ist. Leer = ohne Einschränkung. |
| Illegale Waren erlauben | Aus | An/Aus | Schmuggelware handeln. |
| Illegaler Routenfilter | Aus | An/Aus | Bei illegalen Waren: legale Route in jedem Sektor; vor Annahme und unterwegs. |
| Leerlauf-Parken | Aus | An/Aus | Nach wiederholten Fehlsuchen an Heimat parken. |
| Autoskalierung | Aus | An/Aus | Nach Training oder [Handelsakademie](../../features/trading-academy.md) Sprung-Regler auf Stufen-Maximum. |
| Handelsregeln ignorieren | Aus | An/Aus | Stations-Handelsbeschränkungen bei der Suche umgehen. |
| MK1-versorgte Stationen ignorieren | An | An/Aus | Stationen mit MK1-Versorgung überspringen. |
| Logbucheinträge | An | An/Aus | Logbuch pro Trade. |
| Sektor-Whitelist | Leer | Sektorliste | Sektoren trotz Bedrohungs-Sperre erlauben. |
| Distanz-Strafe | 50% | 0–100% | Wie stark weite Sprünge Angebote abwerten. |

### Mehrere Einkäufe in einer Tour

Bei **Max. Trades pro Zyklus** > 1 kann MK4 mehrere Kaufen→Liefern-Schritte verketten. Pro-Ziel-Lieferbudgets verhindern Überfüllung eines einzelnen Kunden bei großen Frachtern.

Ist die **Mindest-Fracht-Regel** aktiv, muss jedes zusätzliche Bein normalerweise mindestens **ein Drittel** des Frachtraums tragen, der sich aus **Min. Frachtnutzung %** ergibt. Das verhindert winzige Restlieferungen bei fast vollem Laderaum. **Kleine Zielauffüllungen erlauben** (Standard an) lässt kleinere Beine dennoch zu, wenn sie das **verbleibende Zielvolumen vollständig** abdecken.

**Rückwärts-Toleranz** hält Extra-Verkäufer kompakt. Das **Min. Spielergeld** aus den globalen Einstellungen gilt weiter.

### Ressourcen, Zwischenprodukte und Handelswaren { #waren-kategorien }

Diese drei Schalter filtern, was MK4 an **spielereigene Ziele** liefert. Galaxy Trader nutzt die **X4-Warenlisten pro Station**.

| Schalter | Welche Waren | Beispiele |
|---|---|---|
| **Ressourcen einbeziehen** | **Ressourcen**-Liste ohne Zwischenprodukt-Flag | Erz, Silizium, Eis, Wasserstoff, Helium, Nividium |
| **Zwischenprodukte einbeziehen** | **Produkt**-Liste plus Zwischenprodukt-Ressourcen | Energiezellen, Graphen, Mikrochips, Rumpfteile |
| **Handelswaren einbeziehen** | **Handelswaren**-Liste | Spacefuel, Drohnenkomponenten, Smart Chips |

**Bau-Lager** steuert **Build-Speicher-Priorität**, nicht diese drei Schalter. **Mehrfachzuordnung:** Handelsware gewinnt.

### Ablauf pro Zyklus

- Training, Reparatur, Geld, Fracht; Autoskalierung möglich.
- Alle vier Lieferklassen-Regler auf 0 → Leerlauf ohne Suche.
- Flotten-Suchrunde, dann **MK4-Cache** oder **Live-Suche**.
- Bewertung nach **Bedarf/Dringlichkeit**, Klassen- und Lieferanten-Priorität, Warenfiltern, Distanz-Strafe.
- Andocken, Blacklists, Budget, Handelsregeln — dann Kauf und Lieferung.

### Wenn kaum beliefert wird

- Alle **Lieferziel-Prioritäten** auf 0 — mindestens einen erhöhen.
- Beide **Lieferanten-Prioritäten** auf 0 — Spieler oder Fraktion aktivieren.
- Abdeckung/Kauf-Distanz zu eng oder Piloten-Cap.
- Warengruppen aus oder Warenkorb zu eng.
- **Nur Heimat beliefern** an, Bedarf außerhalb.
- Bedrohungs-Sperre — **Sektor-Whitelist** oder permanente Karten-Pins nutzen.
- **Stations-Sperrliste** / Freigabeliste zu eng, oder **Min. Stationsspeicher %** bereits erreicht.

### MK4 Schnelleinrichtung (60 Sekunden)

1. **GalaxyTrader MK4 Versorgung** zuweisen.
2. **Heimat** und ggf. **Zur Heimatstation zuweisen**.
3. **Build-Speicher** und **Stations**-Priorität setzen (10/8 für Fabriken).
4. Abdeckung und Kauf-Distanz.
5. Lieferanten-Priorität und Warengruppen.
6. **Max. Trades pro Zyklus** bei 3 lassen für volle Touren.

**Ideal für:** Eigene Stationen vom Markt versorgen, während MK3 den Gewinnhandel macht.

```mermaid
flowchart TD
A[Nächste Versorgung] --> B[Training Reparatur Geld Autoskalierung]
B --> C{Alle Lieferklassen-Regler auf 0?}
C -->|Ja| IDLE[60 bis 75 Sekunden warten keine Suche]
IDLE --> A
C -->|Nein| D[Warten auf Flotten-Suchrunde]
D --> E{MK4 Cache oder Live?}
E -->|Nein| R[Backoff erneut versuchen]
R --> IP{Leerlauf-Parken an?}
IP -->|Ja| PARK[An Heimat parken]
PARK --> A
IP -->|Nein| N[Warten neu versuchen]
N --> A
E -->|Ja| S[Bedarf Dringlichkeit Klassen-Priorität]
S --> T{Ressourcen Zwischenprodukte Handelswaren?}
T --> U{MK1-versorgte überspringen?}
U --> V{Nur Heimat beliefern?}
V --> W[Lieferanten Spieler Fraktion Priorität 0-10]
W --> F{Max Trades größer 1?}
F -->|Ja| G[Mehrfach-Einkauf Rückwärts-Toleranz Min-Fracht wenn an]
F -->|Nein| H[Ein Kauf eine Lieferung]
G --> I[Blacklists Andocken Geld Handelsregeln illegale Route]
H --> I
I --> J[Fliegen kaufen liefern interne Spieler-Lieferung]
J --> A
```
