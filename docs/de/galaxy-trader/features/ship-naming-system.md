---
title: "Schiffsbenennungs-System"
lang: de
original_id: 53
translation_id: 16
original_url: "https://crapcode.dev/de/features/ship-naming-system.html"
exported: 2026-10-15
---

Anpassung der Schiffsnamensanzeige

## Übersicht

Galaxy Trader kann Ihre Schiffe automatisch umbenennen, um Rang, Level, EP und aktuelle Tätigkeit anzuzeigen. Statt generischer Namen sehen Sie sofort, was jeder Pilot tut und wie erfahren er ist.

Die Funktion ist standardmäßig aus. Aktivieren Sie sie in den [Globalen Einstellungen](../management/global-settings.md) unter Schiffsbenennung.

## Legacy-Modus

Die klassische Darstellung: Einzelteile ein- oder ausschalten und jeweils als **Präfix** oder **Suffix** platzieren. Standard, wenn die Schiffsbenennung aktiv ist.

| Element | Beispiel | Standard-Position |
|---|---|---|
| Status | TD (Handel) | Präfix |
| Rang | Kaufmann | Suffix |
| Level | Lv12 | Suffix |
| EP | 3850 EP | Suffix |
| Schiffsklasse | M | Suffix |

Klick zum Ein-/Ausschalten; Rechtsklick wechselt zwischen Präfix und Suffix. Mit Standardpositionen z. B.: *TD Mercury Hauler Kaufmann Lv12 3850 EP*.

**Heimatsektor anzeigen** (eigener Schalter) fügt den GT-Heimatsektor des Auftrags als weiteres Präfix oder Suffix hinzu — unabhängig von den Muster-Platzhaltern unten.

## Muster-Modus

Der Muster-Modus ersetzt die Legacy-Schalter durch ein **Namensmuster** mit `{TOKEN}`-Platzhaltern. Einstellung in [Globalen Einstellungen](../management/global-settings.md) → Schiffsbenennung.

- **Nur GT-EP** — Muster-Modus erfordert Galaxy-Trader-EP (**Nur Vanilla-EP** muss aus sein). Bei Vanilla-EP wechseln Speicherstände mit Muster zurück auf Legacy.
- **Standardmuster** — `{OPSTATE} {STATUS} {MODEL} ({RANK} {LVL_LABEL} XP:{XP})`
- **Großbuchstaben** — Exakte Schreibweise wie `{MODEL}`; Kleinbuchstaben-Varianten werden nicht unterstützt.
- **Leere Platzhalter entfallen** — Fehlende Werte erzeugen nichts (keine überzähligen Leerzeichen).
- **128 Zeichen Limit** — Längere Namen werden gekürzt.
- **Legende im Spiel** — Im Menü der Globalen Einstellungen erscheinen dieselben Platzhaltergruppen im Muster-Modus.

### Schiff

| Platzhalter | Anzeige |
|---|---|
| `{MODEL}` | Schiffsmodellname (`{MACRO}` — gleicher Wert) |
| `{MODELBASE}` | Gekürzter Modell-Basisname |
| `{TYPENAME}` | Schiffstypname (`{TYPE}` — gleicher Wert) |
| `{BASE}` | Benutzer-/Originalname aus Flottenumbenennung oder Register (`{CUSTOM}`, `{BASENAME}` — gleicher Wert) |
| `{ID}` | Schiffs-ID (`{IDCODE}` — gleicher Wert) |
| `{CLASS}` | Größenbuchstabe S / M / L / XL (`{SIZE}` — gleicher Wert) |
| `{CLASSNAME}` | Größenwort, z. B. small / medium / large (`{SIZENAME}` — gleicher Wert) |

### Galaxy-Trader-EP

| Platzhalter | Anzeige |
|---|---|
| `{XP}` | Aktuelle GT-Pilot-EP |
| `{LVL}` | Pilot-Level (`{LEVEL}` — gleicher Wert) |
| `{LVL_LABEL}` | Level mit Label, z. B. *Lv.12* |
| `{RANK}` | GT-Rangtitel, z. B. Kaufmann (`{TITLE}` — gleicher Wert) |
| `{RANKNUM}` | Rangindex 1–6 (aus Level) |
| `{STARS}` | Sterneanzahl 1–5 (aus Level) |

### Vanilla-Pilotenfähigkeiten

| Platzhalter | Anzeige |
|---|---|
| `{MGMT}` | Vanilla-Management-Fähigkeit |
| `{PILOTSKILL}` | Vanilla-Pilotenfähigkeit |

### Heimat

| Platzhalter | Anzeige |
|---|---|
| `{HOME}` | GT-Heimatsektor des Auftrags (`{HOMESECTOR}` — gleicher Wert) |
| `{HOMESTATION}` | Heimatstationsname (wenn Heimat eine Station ist) |
| `{HOMESTATIONID}` | Heimatstations-ID |

### Besatzung und Auftrag

| Platzhalter | Anzeige |
|---|---|
| `{PILOT}` | Pilotenname |
| `{PILOTID}` | Piloten-ID |
| `{FLEET}` | Flottenname, oder *-* wenn keine |
| `{COMMANDER}` | Kommandeurschiffsname (nur Untergebene) |
| `{COMMANDERID}` | Kommandeur-ID |
| `{ORDER}` | Aktuelle Standardauftrags-ID (z. B. GalaxyTraderMK3) |
| `{DORDER}` | Kurzer Befehlsname: MK1, MK2, MK3, MK4, MINER oder EXPLORER. Untergebene nutzen den Befehl des Kommandanten. Leer, wenn kein Galaxy-Trader-Befehl läuft. |

### Sektor und Statistik

| Platzhalter | Anzeige |
|---|---|
| `{SECTOR}` | Sektor, in dem das Schiff gerade ist |
| `{PROFIT}` | Pilot-Lebenszeitgewinn (Credits, GT-Register) |
| `{TRADES}` | Pilot-Lebenszeithandel |
| `{SHIPPROFIT}` | Rumpf-Lebenszeitgewinn (GT-Schiffsregister) |
| `{SHIPTRADES}` | Rumpf-Lebenszeithandel |

### Status-Platzhalter

Abkürzungen nutzen die Standardwerte in der Tabelle unten (anpassbar unter Globale Einstellungen → Schiffsstatus-Benennung). Mehrere Flags können gleichzeitig aktiv sein — z. B. *RR CL* bei Umleitung während Frachtverkauf.

| Platzhalter | Anzeige |
|---|---|
| `{OPSTATE}` | **Alle aktiven Betriebs-Flags**, leerzeichengetrennt (z. B. *RR CL*, *PE*, *CB RR*). Empfohlen bei viel gleichzeitiger Aktivität. |
| `{STATUS}` | **Einzelner Legacy-Status** nur bei blockiert, Training, Fallback-Suche oder isoliert — sonst leer. Überschneidet sich mit atomaren Tokens; meist `{OPSTATE}` verwenden. |
| `{RS}` | Nur Auffüllung (nicht zusammen mit Reparatur) |
| `{RP}` | Nur Reparatur (nicht zusammen mit Auffüllung) |
| `{MT}` | Wartung (Reparatur **und** Auffüllung zusammen) |
| `{TR}` | Training |
| `{ES}` | Flucht |
| `{RR}` | Umleitung |
| `{CL}` | Frachtverkauf (gestrandete Ware) |
| `{UR}` | Unerreichbar (Blacklist/Pfad blockiert alle profitablen Routen) |
| `{PE}` | [Pilotenaustausch](pilot-exchange.md) läuft |
| `{BL}` | Route blockiert |
| `{FB}` | Fallback-Suche |
| `{IS}` | Isoliert (in einem Sektor fest) |
| `{CB}` | MK3-eigene Fraktions-Blacklist aktiv — **bereits in `{OPSTATE}` enthalten**; `{CB}` nicht mit `{OPSTATE}` kombinieren |

`{TD}` und `{IDLE}` existieren zur Kompatibilität, sind im Muster-Modus aber **immer leer**. Für klassisches Handel/Untätig Legacy-Modus nutzen oder Aktivität über `{OPSTATE}` / atomare Tokens aufbauen.

### Umschlossenes `{OPSTATE}`

Zeichen **direkt innerhalb** der geschweiften Klammern um `OPSTATE` wiederholen die Umrandung **pro** aktivem Flag:

- `{[OPSTATE]}` → *[RR][CL]* bei Aktivität; leer wenn untätig
- `{-OPSTATE-}` → *-RR--CL-* bei Aktivität; leer wenn untätig
- Normales `{OPSTATE}` → *RR CL* (mit Leerzeichen, ohne Umrandung)

Führende und nachgestellte Leerzeichen werden nach der Ersetzung aller Tokens entfernt.

### Muster-Beispiele

- Standard — `{OPSTATE} {STATUS} {MODEL} ({RANK} {LVL_LABEL} XP:{XP})`
- Kompakte Flags — `{[OPSTATE]} {MODELBASE} {LVL}/{STARS}`
- Flottenübersicht — `{SECTOR} | {PILOT} | {ORDER} | {HOMESTATION}`
- Statistik — `{MODEL} {SHIPPROFIT}Cr / {SHIPTRADES}t ({PROFIT}Cr Pilot)`

## Beispielnamen (Legacy)

Mit allen Elementen in Standardposition: *TD Mercury Hauler Kaufmann Lv12 3850 EP*

Nur Status: *TD Mercury Hauler*

## Schiffsnamen-Quelle

Standard: Modellname. In den Globalen Einstellungen wählbar:

- **Modellname** (Standard)
- **Typname**
- **Modell-Basis**
- **Benutzerdefinierter Name** (über Flottenverwaltung)

## Status-Abkürzungen

Für Legacy-Status-Präfixe und Muster-Tokens (`{OPSTATE}`, `{STATUS}`, atomare Status-Tokens). Anpassung unter Globale Einstellungen → **Schiffsstatus-Benennung**:

| Status | Standard | Bedeutung |
|---|---|---|
| Handel | TD | Aktiver Handel |
| Training | TR | An Trainingsstation |
| Reparatur | RP | Reparatur |
| Auffüllung | RS | Ausrüstung auffüllen |
| Wartung | MT | Reparatur und Auffüllung zusammen |
| Flucht | ES | Vor Feinden fliehen |
| Umleitung | RR | Alternative Route suchen |
| Frachtverkauf | CL | Gestrandete Ware verkaufen |
| Blockiert | BL | Route blockiert |
| Unerreichbar | UR | Alle profitablen Routen durch Blacklist oder Pfad blockiert |
| Fallback | FB | Fallback-Suche |
| Isoliert | IS | In einem Sektor fest |
| Untätig | ID | Warten auf Arbeit |
| Pilotenaustausch | PE | Andocken oder Tausch während [Pilotenaustausch](pilot-exchange.md) |
| Eigene Blacklist | CB | MK3-Schiff von Fraktions-Blacklist betroffen |

## Pilotlisten-Anzeige (T:[Level])

In Besatzungsdialogen können Galaxy Trader-Piloten das Präfix **T:[Level]** (z. B. *T:12*) vor dem Namen haben — so erkennen Sie schnell das GT-Level bei der Crew-Zuweisung. Höhere Level werden für größere Schiffe bevorzugt.

## Einstellungen

In den [Globalen Einstellungen](../management/global-settings.md) → Schiffsbenennung:

| Einstellung | Standard | Funktion |
|---|---|---|
| Schiffsumbenennung aktivieren | Aus | Hauptschalter. Ausschalten stellt den gespeicherten Originalnamen jedes Galaxy-Trader-Schiffs wieder her. |
| Benennungsmodus | Legacy | **Legacy** — Präfix/Suffix-Schalter. **Muster** — Namensmuster (nur GT-EP). |
| Namensmuster | Siehe Muster-Modus | Nur im Muster-Modus. Leeres Feld = Standardmuster. |
| Standard-Namensquelle | Modellname | Legacy-Basisname: Modellname → Typname → Modell-Basis → Benutzerdefiniert |
| EP / Rang / Level / Klasse / Status anzeigen | Variiert | Nur Legacy — jeweils Präfix oder Suffix |
| Heimatsektor anzeigen | Aus | GT-Heimatsektor (Präfix oder Suffix); in beiden Modi |

## Tipps

- Namen aktualisieren sich in Echtzeit mit dem Pilotenzustand.
- Das Benennungssystem ist die einfachste Möglichkeit, die Flotte auf der Karte zu überwachen.
- Bei großer Flotte helfen Status-Präfixe, Schiffe mit Bedarf (Reparatur, Training, untätig) schnell zu erkennen.
- Benutzerdefinierte Namen aus der Flottenverwaltung bleiben im System erhalten.
