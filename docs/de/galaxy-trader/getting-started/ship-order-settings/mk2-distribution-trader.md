---
title: "MK2 Verteilungshändler"
lang: de
original_id: 62
translation_id: 61
original_url: "https://crapcode.dev/de/getting-started/ship-order-settings/mk2-verteilungshändler.html"
exported: 2026-10-15
---

## Galaxy Trader MK2 — Verteilungshändler

*Seit **v0.15.14**: **Auto-Source**-Modus (nur Ziele, NPC-Marktkauf) und **Lieferanten-Preisobergrenze**.*

MK2 ist für **Ihr eigenes Stationsnetz**: Waren werden zu eingetragenen **Zielstationen** geliefert, gesteuert über den Füllstand relativ zum Lagerziel. Es ist **kein** frei streifender Markt-Jäger — dafür ist **Galaxy Trader MK3** (oder MK4-Versorgung) gedacht.

Zwei Versorgungsarten: **Klassische Verteilung** — **Quellenliste** und **Zielliste** füllen, MK2 entnimmt Überschuss an Ihren Quellen; **Auto-Source** — **Quellenliste** leer lassen, nur Ziele setzen, MK2 kauft bei NPC-Verkaufsangeboten innerhalb **Max. Distanz** (spielereigene Lieferanten zuerst, dann günstigstes Angebot unter **Lieferanten-Preisobergrenze**). Im klassischen Modus ein **schwellenbasierter** Verteiler mit **Sticky**-Route und optionalem **Bidirektional-Modus** (Quelle→Ziel und Ziel→Quelle in derselben Suche; in Auto-Source aus). **Angebotseinstellungen ignorieren** ermöglicht interne Ware-Exchange-Transfers zwischen Ihren Stationen.

![order mk2](../../../../assets/images/galaxy-trader/order-mk2.png)

| Einstellung | Standard | Bereich | Beschreibung |
|---|---|---|---|
| Heimatstation | Keine | Station | Anker-/Kontextstation für das Verteilernetz. |
| Heimatsektor | Keiner | Sektor | Optionaler Sektor-Anker für **Leerlauf-Parken**, wenn keine Heimatstation gesetzt ist. |
| Zielliste | Leer | Stationsliste | Stationen zum Liefern (Mangel). Bei Auto-Source erforderlich, wenn Quellen leer sind. |
| Quellenliste | Leer | Stationsliste | Stationen zum Entnehmen (Überschuss). Leer lassen für Auto-Source (Marktkauf). |
| Min. Lager % | 20 | 0–98 | „Braucht Hilfe“-Zone: Stationen, die *beliefert* werden sollen, haben darunter Vorrang. Bidirektional aus: nur Zielliste. Siehe [Lagerschwellen](#lagerschwellen). |
| Statisches Lager % | 40 | 0–99 | Abgabe-Schwelle: die Station, die *abgibt*, muss darüber liegen. Siehe [Lagerschwellen](#lagerschwellen). |
| Max. Lager % | 70 | 0–100 | Überschuss-Schwelle: darüber darf die abgebende Station auch Stationen beliefern, die noch nicht dringend sind. Siehe [Lagerschwellen](#lagerschwellen). |
| Bidirektionaler Modus | Aus | An/Aus | Bei An prüft MK2 **Quelle→Ziel und Ziel→Quelle** (keine Lieferungen innerhalb derselben Liste). Min bleibt die Dringlichkeit der zu beliefernden Station, Statisch/Max die Schwellen der abgebenden Station — auch eine Station auf der Quellenliste kann also beliefert werden. Aus = nur Quelle→Ziel; die drei Schwellen bleiben unabhängig (keine erzwungene Reihenfolge Min < Statisch < Max). |
| Angebotseinstellungen ignorieren | Aus | An/Aus | Interne Lagertransfers per Ware Exchange (z. B. Forschungspuffer → Handelsstation) ohne normale Kauf/Verkauf-Angebote. Unabhängig von Handelsregeln ignorieren. |
| Auto-Waren | An | An/Aus | Auto-Auswahl gültiger Waren. Empfohlen An. |
| Warenkorb | Leer | Warenliste | Manuelle Steuerung. Nur bei Auto-Waren Aus. |
| Max. Distanz | Fähigkeitsbasiert | 0–25 Sprünge | Reichweite des Schiffs. Bei Auto-Source: Suchradius für NPC-Verkaufsangebote. |
| Lieferanten-Preisobergrenze | 90 | 0–200 | Maximaler Relativpreis beim Kauf von NPC-Lieferanten (ab v0.15.14). Gilt in Auto-Source und wenn eine NPC-Station in der Quellenliste steht. 100 = Galaxiedurchschnitt; 90 = bis 10 % über Durchschnitt (Standard). Niedriger = großzügiger (höhere Kaufpreise erlaubt); höher = strenger. Spielereigene Lieferanten haben Vorrang (Obergrenze gilt nicht für sie). |
| Illegale Waren erlauben | Aus | An/Aus | Ob Schmuggelware gehandelt wird. |
| Illegale-Route-Filter | Aus | An/Aus | Mit illegalen Waren erlaubt: nur legale Route; wird im Flug an Sektorübergängen durchgesetzt. |
| Logbucheinträge | An | An/Aus | Seit v0.17.5. Schreibt MK2-Versorgungszeilen ins Logbuch. Assist-Untergebene erben die Einstellung. |
| Leerlauf-Parken | Aus | An/Aus | Nach wiederholten Fehlsuchen mit leerem Frachtraum an Heimatstation oder Heimatsektor parken. |
| Autoskalierung | Aus | An/Aus | Nach Training oder [Handelsakademie](../../features/trading-academy.md) Max. Distanz auf Piloten-Stufe setzen. |
| Handelsregeln ignorieren | Aus | An/Aus | Umgeht Handelsbeschränkungen. |
| Geringe Mengen erlauben | Aus | An/Aus | Niedrige Handelsmengen akzeptieren (Pilot L6+ / kritische Ziele steuern weiterhin, wann der Modus greifen darf). |
| Geringe Mengen-Schwelle % | 10 | 1–50 | Mindestvolumen bei aktiviertem Geringe Mengen. Nutzt den Regler unverändert (1–50); das Pilotenlevel hebt die Schwelle nicht mehr an. |
| Flottenkoordination | An | An/Aus | Reservierungs-Sharing. (Erweitert) |
| Benachrichtigungsstufe | 1 | 0–2 | 0=Ruhig, 1=Normal, 2=Ausführlich. |

**MK1 vs MK2 vs MK3:** MK1 dient **einer** Heimatstation (Verkauf und optional Versorgung). MK2 balanciert **viele** Ziele (eigene Stationen oder NPC-Markt) nach Ware. MK3 handelt frei auf dem Markt nach Gewinn.

### Auto-Source-Modus (nur Ziele, ab v0.15.14)

**Quellenliste** leer lassen und **Zielliste** füllen. MK2 kauft passende Waren bei NPC- (und Spieler-)Verkaufsangeboten innerhalb **Max. Distanz** und liefert an Ihre Ziele. **Bidirektionaler Modus** ist ausgeschaltet. Klassische Quellenschwellen (Statisch / Max) gelten nicht — nur Ziel-Dringlichkeit (Min) und die **Lieferanten-Preisobergrenze** steuern, welche NPC-Angebote akzeptiert werden. Sinnvoll, wenn Sie Fabriken versorgen wollen, ohne eine Quellenliste zu pflegen.

### Ein Zyklus in Kurzform

- Befehlsparameter neu laden; **Max. Distanz** wird durch Piloten-Skill begrenzt.
- Gültige Zielliste (und Quellenliste, außer bei Auto-Source) aufbauen.
- Waren ermitteln: **Auto-Waren** koppelt Quellen-Output an Zielbedarf (klassisch) oder nur Zielbedarf (Auto-Source), oder **Warenkorb** wenn Auto-Waren aus ist.
- Kauf an Quelle / Verkauf am Ziel bewerten (Schwellen, Fairness, Mindestmenge, Sticky; klassisch + Bidirektional: Quelle→Ziel und Ziel→Quelle in *derselben* Suche); ein bester Lauf wird gewählt.
- Diesen Lauf fliegen, dann kurze Pause mit Jitter und erneut suchen.

### Wenn nichts passiert

- Alle Quellen liegen noch unter **Statisches Lager %** — noch keine Abgabe erlaubt (nur klassischer Modus).
- Kein NPC-Verkaufsangebot innerhalb **Max. Distanz** unter **Lieferanten-Preisobergrenze** — Regler senken (großzügiger) oder Distanz vergrößern (Auto-Source oder NPC-Quellen).
- Kein Ziel dringend genug und keine Quelle im **Überlauf**-Band — Schwellen passen vielleicht nicht zu Ihrer Produktion.
- Listen leer, Stationen weg, oder **Max. Distanz** zu klein für die gewünschte Kette.
- Fremde Fracht an Bord. Das Schiff lädt sie an einer gelisteten Station ab, bevor der nächste Verteilungslauf startet. Mit **Angebotseinstellungen ignorieren** können eigene Stationen die Fracht auch ohne Kaufangebot in freies Lager nehmen.
- **Geringe Mengen erlauben** (und **Geringe Mengen-Schwelle %**) aktivieren, wenn nur Mini-Trades gefunden werden.

### MK2 Schnelleinrichtung

**Klassisch:** 1. **Galaxy Trader MK2** zuweisen. 2. **Heimatstation** setzen. 3. **Zielliste** füllen. 4. **Quellenliste** füllen. 5. Min/Statisch/Max Lager auf Standard lassen. 6. **Bidirektional** nur einschalten, wenn auch von der Zielliste zurück zur Quellenliste geliefert werden soll (sonst aus lassen für strikt Quelle→Ziel).

**Auto-Source:** Schritte 1–3 — **Quellenliste** leer lassen. **Lieferanten-Preisobergrenze** (Standard 90) anpassen, wenn NPC-Käufe zu teuer oder zu selten sind.

**Typische Einsätze:** Mehrstufige eigene Produktionsketten; Hub-and-Spoke-Logistik; Lagerstände stabil halten ohne ständige Wiederholaufträge.

### Beispiel-Setups

**Auto-Waren** eingeschaltet lassen, außer Sie brauchen einen manuellen **Warenkorb**. Schwellen unten: Standard **20 / 40 / 70**, falls nicht anders angegeben.

#### 1. Nur Produkte abgeben (Bidirektional aus)

**Ziel:** Überschuss eines Produzenten an einen oder mehrere Abnehmer bringen. Keine Versorgung in die Gegenrichtung.

- **Quellenliste:** Nahrungsfabrik (BoFu, Medizinische Vorräte)
- **Zielliste:** Handelshub und/oder Stationen, die diese Produkte kaufen
- **Bidirektional:** Aus

MK2 fährt nur Quelle→Ziel. Ressourcen der Nahrungsfabrik (Wasser, Energie) holt dieser Befehl *nicht* — dafür ein zweites MK2, MK4 oder Miner.

#### 2. Auto-Source: Fabriken vom Markt versorgen

**Ziel:** Fabriken auffüllen, ohne eine eigene Lieferantenliste zu pflegen.

- **Quellenliste:** Leer
- **Zielliste:** Fabriken mit Ressourcenbedarf
- **Bidirektional:** Aus (wird erzwungen)
- **Lieferanten-Preisobergrenze:** 90 (senken, wenn zu wenige Käufe; erhöhen, wenn Käufe zu teuer)

MK2 kauft passende NPC- (und Spieler-)Verkaufsangebote innerhalb **Max. Distanz** und liefert an die gelisteten Ziele.

#### 3. Zwei Stationen gegenseitig ausgleichen

**Ziel:** Zwei eigene Stationen, die jeweils produzieren und voneinander brauchen.

- **Quellenliste:** Station A
- **Zielliste:** Station B
- **Bidirektional:** An

In derselben Suche werden A→B und B→A bewertet. Min gilt jeweils für die Station, die beliefert werden soll. Bidirektional aus, wenn nur A→B gewünscht ist.

#### 4. Drei Stationen, gemischte Waren (Produkte raus, Ressourcen rein)

**Ziel:** Ein Komplex gibt Produkte ab und wird zugleich mit Ressourcen von Schwesterstationen versorgt — typisches Dreieck aus Fabrik, Lieferanten und Hub.

- **Station F — Nahrungskomplex:** produziert BoFu und Medizinische Vorräte; braucht Energiezellen und Wasser
- **Station W — Wasserwerk:** produziert Wasser (braucht ggf. Energiezellen)
- **Station E — Energiewerk:** produziert Energiezellen
- **Station H — Handelshub** (optional, empfohlen): kauft BoFu / Medizinische Vorräte

**Listen:**

- **Quellenliste:** Nahrungskomplex (F)
- **Zielliste:** Handelshub (H), Wasserwerk (W), Energiewerk (E)
- **Bidirektional:** An
- **Auto-Waren:** An

**Was MK2 macht:**

- **Richtung F→Ziel:** BoFu / Medizin von F zum Hub, wenn der Hub dringend ist (≤ Min) oder F im Überlauf (> Max) liegt.
- **Richtung Ziel→F:** Wasser von W nach F und Energie von E nach F, wenn die Lagerstände von F in die Min-Zone fallen — F wird dann beliefert, deshalb gilt Min für F, obwohl F auf der Quellenliste steht.
- Lieferungen *zwischen* Stationen derselben Zielliste (z. B. E→W) macht dieser Befehl **nicht**. Dafür Energie auf die Quellenliste und Wasser auf die Zielliste setzen — oder ein zweites MK2 nutzen.

```mermaid
flowchart LR
F[Nahrungskomplex F
Quellenliste
BoFu Med raus
Energie Wasser rein]
H[Handelshub H
Zielliste]
W[Wasserwerk W
Zielliste]
E[Energiewerk E
Zielliste]
F -->|Produkte zum Hub| H
W -->|Wasser nach F wenn F knapp| F
E -->|Energie nach F wenn F knapp| F
```

**Tipp:** Wenn Sie Min erhöhen und die Flotte plötzlich F versorgt statt Produkte zu exportieren, ist das bei Bidirektional an normal — Min misst, wie dringend eine Station beliefert werden muss. Nur exportieren? Bidirektional aus und F mit einem zweiten Befehl versorgen (Auto-Source-MK2 oder MK4).

#### 5. Hub mit mehreren Quellen

**Ziel:** Mehrere Produzenten füllen einen gemeinsamen Hub.

- **Quellenliste:** Mehrere Fabriken / Raffinerien
- **Zielliste:** Ein Handelshub (oder wenige)
- **Bidirektional:** Aus (außer der Hub soll Überschuss zurück an die Fabriken schieben)

Fairness- und Sticky-Bewertung verteilen die Arbeit, damit nicht immer nur dieselbe Fabrik geleert wird.

### Lagerschwellen

Diese drei Prozentwerte steuern, *wann* MK2 liefert. Der Füllstand ist **aktueller Bestand ÷ Zielbestand × 100** pro Ware und Station.

**Wichtig:** Min / Statisch / Max gelten für die **Rolle auf diesem Lauf** (wer beliefert wird, wer abgibt) — nicht fest für „Zielliste“ gegen „Quellenliste“. Bidirektional aus: die Listen passen zu den Rollen (Quelle gibt ab, Ziel wird beliefert). Bidirektional an: bei Läufen Ziel→Quelle tauschen die Rollen für die Bewertung.

| Schwelle | Rolle | Wirkung |
|---|---|---|
| **Min. Lager %** | Dringlichkeit der Belieferung | Eine Station, die beliefert werden soll und bei **≤ Min** liegt, ist in der „braucht Hilfe“-Zone und hat **Vorrang**. Hat die abgebende Station nur moderaten Überschuss (zwischen Statisch und Max), beliefert sie *nur* Stationen unter Min. |
| **Statisches Lager %** | Abgabe-Schwelle | Eine Station, die abgeben soll und bei **≤ Statisch** liegt, wird **nicht** als Lieferant genutzt. Sie muss *darüber* liegen. Je weiter über Statisch, desto attraktiver die Abgabe. |
| **Max. Lager %** | Überschuss-Schwelle | Liegt die abgebende Station **> Max** *und* mindestens 10 % über der zu beliefernden Station, darf sie auch Stationen oberhalb von Min beliefern — „Überlauf“-Verteilung statt nur Notfälle. |

**Zusammenspiel:**

- Bidirektional **an**: der Mod erzwingt **Min < Statisch < Max** (höheres Min kann Statisch/Max automatisch anheben).
- Bidirektional **aus**: die drei Werte bleiben unabhängig (z. B. hohes Min bei niedrigem Statisch für einseitiges Auffüllen oder Leeren).
- Abgebende Station unter Statisch → keine Abgabe.
- Abgebende Station zwischen Statisch und Max → nur dringende Belieferung unter Min.
- Abgebende Station über Max → auch Belieferung oberhalb Min möglich (mit 10 %-Abstand gegen Hin-und-Her).

**Beispiel (Standard 20 / 40 / 70, nur eine Richtung):** Abgebende Station 50 %, zu beliefernde Station 25 %: über Statisch (40) und über Min (20) → kein Zwang zum Lauf. Abgebende Station 80 %, zu beliefernde Station 30 %: über Max (70), und 80 > 30+10 → Lauf erlaubt (Überlauf).

**Bidirektional-Beispiel:** Fabrik auf der Quellenliste bei 80 % Wasser; Wasserwerk auf der Zielliste; Bidirektional an. Bei Min 20 ist die Fabrik noch nicht dringend (80 % > 20) — Produktabgabe Quelle→Ziel gewinnt meist. Min auf 90: Wasser der Fabrik (80 % ≤ 90) wird dringend — MK2 priorisiert Wasser vom Wasserwerk zur Fabrik. Das ist Min für die Station, die beliefert wird — kein „vertauschtes“ Min für die Quellenliste.

**Tipp:** Nur Quelle→Ziel (Produkte abgeben, keine Gegenrichtung)? **Bidirektional** aus. Beide Richtungen ausgleichen? An lassen und Min als „wie leer eine Station sein muss, bevor sie Vorrang beim Beliefern bekommt“ verstehen — auch für Stationen auf der Quellenliste, wenn sie beliefert werden.

**Einstieg:** Konservativ 20 / 40 / 70. Etwas aggressiveres Ausgleichen: 25 / 45 / 75.

#### Bidirektionale Bewertung (Rollen)

Bei Bidirektional an wird jedes Quelle–Ziel-Paar in beide Richtungen bewertet. Min / Statisch / Max folgen der *Rolle auf diesem Lauf*, nicht dem Listennamen.

```mermaid
flowchart TD
START[Bidirektional an] --> PAIR[Jedes Quelle-Ziel-Paar beide Richtungen bewerten]
PAIR --> FWD[Richtung Quelle zu Ziel]
PAIR --> REV[Richtung Ziel zu Quelle]
FWD --> FSUP[Quellenliste gibt ab
Statisch und Max gelten]
FWD --> FREC[Zielliste wird beliefert
Min gilt]
REV --> RSUP[Zielliste gibt ab
Statisch und Max gelten]
REV --> RREC[Quellenliste wird beliefert
Min gilt]
FSUP --> SCORE[Schwellen anwenden Score besten Lauf wählen]
FREC --> SCORE
RSUP --> SCORE
RREC --> SCORE
SCORE --> BEST{Bester Kandidat?}
BEST -->|Quelle zu Ziel| DOF[Kauf an Quelle Lieferung an Ziel]
BEST -->|Ziel zu Quelle| DOR[Kauf am Ziel Lieferung an Quelle]
BEST -->|Keiner| WAIT[Warten]
EX[Beispiel Min 90 Quelle bei 80 Prozent Wasser] --> RREC
```

#### Hauptschleife

```mermaid
flowchart TD
A[Hauptschleife] --> B[Befehl neu laden Autoskalierung begrenzt Sprünge]
B --> C[Quellen und Ziele aufbauen]
C --> D{Ziele gültig?}
D -->|Nein| E[Warten gestufte Pause no_trade_retry]
E --> IP{Idle Parking an?}
IP -->|Ja| PARK[An Heimat parken]
PARK --> A
IP -->|Nein| A
D -->|Ja| MODE{Quellenliste leer?}
MODE -->|Ja Auto-Source| AS[Bidirektional aus
NPC-Marktkauf unter Lieferanten-Preisobergrenze]
MODE -->|Nein klassisch| CL[Klassisch Quellen plus Ziele
Bidirektional optional beide Richtungen dieselbe Suche]
AS --> F[Wartung dann kurze Pause]
CL --> F
F --> G{Unerwartete Fracht an Bord?}
G -->|Ja| H[An gelisteter Station abladen. Angebotseinstellungen ignorieren kann freies Spielerlager nutzen]
H --> HE{Laderaum leer?}
HE -->|Nein| E
HE -->|Ja| I[Waren Auto-Korb oder manueller Korb]
G -->|Nein| I
I --> L[Läufe bewerten Min Statisch Max Sticky]
L --> V[Einen besten Lauf wählen]
V --> W{Kandidat gefunden?}
W -->|Nein| E
W -->|Ja| X{Blacklist oder illegale Route blockiert?}
X -->|Ja| E
X -->|Nein| Y[Kauf dann Verkauf einreihen]
Y --> Z[EP Sticky Backoff zurücksetzen]
Z --> AD[Such-Takt mit Jitter]
AD --> A
```
