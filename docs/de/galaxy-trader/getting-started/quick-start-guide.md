---
title: "Schnellstart-Guide"
lang: de
original_id: 45
translation_id: 3
original_url: "https://crapcode.dev/de/getting-started/quick-start-guide.html"
exported: 2026-10-26
---

Starten Sie Ihren ersten Galaxy Trader MK3 in wenigen Minuten. Dieser Guide führt Sie durch die Grundlagen: Befehl zuweisen, richtige Einstellungen wählen und verstehen, was Ihr Händler tun wird. Keine Mod-Erfahrung nötig.

## Ihr erster Galaxy Trader

### Voraussetzungen

Bevor Sie den ersten Galaxy Trader-Befehl zuweisen:

- Ein Schiff (S-, M-, L- oder XL-Klasse Händler)
- Ein Pilot dem Schiff zugewiesen
- Start-Credits (mindestens einige Tausend)

### Schritt 1: zuweisen

1. Schiff auswählen
2. Befehlsmenü öffnen
3. „Galaxy Trader MK3" in der Kategorie Handel finden
4. Klicken zum Zuweisen

### Schritt 2: Grundlagen konfigurieren

Die wichtigsten Einstellungen beim Start:

- **Heimatbasis** — Wählen Sie einen Sektor oder eine Station als Heimat des Schiffes. Der Händler sucht Geschäfte in Reichweite. Ein belebter Sektor mit vielen Stationen funktioniert am besten.
- **Max Kauf-Distanz / Max Verkaufs-Distanz** — Wie weit das Schiff reist. Begrenzt durch die Pilotenfertigkeit (neue Piloten 1–3 Sprünge, Veteranen bis 25). Auf Maximum lassen.
- **Auto-Waren** — AN lassen. Das Schiff ermittelt profitable Waren. Nur aus, wenn Sie den Handel auf bestimmte Güter beschränken wollen.

Das war's. Das Schiff wird: profitable Routen suchen, günstig kaufen, zum Käufer fliegen und teurer verkaufen, EP verdienen und mit der Zeit aufleveln und neue Fähigkeiten freischalten.

### Was als Nächstes kommt

Mit steigender Erfahrung:

- **Level 3** — Längere Handelsreichweite
- **Level 6+** — Bedrohungserkennung (meidet feindliche Sektoren)
- **Level 9+** — Gravidar-Intelligenz (entdeckt neue Stationen, aktualisiert Handelsabonnement)
- **Level 12+** — Auto-Reparatur
- **Level 15** — Meister-Händler, defensive Ausrüstung, maximale Reichweite

### Tipps zum Einstieg

- Starten Sie mit 2 Schiffen in verschiedenen Sektoren für unterschiedliche Heimatmärkte.
- Lassen Sie die meisten Einstellungen auf Standard. Die Mod funktioniert gut out-of-the-box.
- Globale Einstellungen (ESC → Erweiterungsoptionen → GalaxyTrader - Globale Einstellungen) für Benachrichtigungen, Auto-Reparatur und Schiffsbenennung.
- Der Pilot-Rang erscheint im Schiffsnamen bei aktivierter Schiffsbenennung.
- Neue Piloten brauchen ein paar Minuten für die erste Route.

### MK1 Stationshändler (60-Sekunden-Setup)

Für einen stationären statt umherziehenden Händler: **Galaxy Trader MK1** zuweisen, **Heimatstation** setzen (muss spielereigen sein), **Max Verkaufs-Distanz** einstellen, optional **Versorgungsstation** aktivieren. MK1 verkauft Ihre Stationsprodukte und füllt optional Ressourcen auf. Optional: **Rückkehr nach Hause zwischen den Zyklen** dockt bei leerem Laderaum vor dem nächsten Auftrag an der Heimat; **Mehrfachhandel zulassen** kann bis zu drei Verkäufe in einer Tour kombinieren. Details: [Galaxy Trader MK1 — Befehlseinstellungen](ship-order-settings/mk1-station-trader.md).

### MK2 Verteilungshändler (60-Sekunden-Setup)

*Auto-Source und Lieferanten-Preisobergrenze seit **v0.15.14**.*

Bei mehreren Stationen: **Galaxy Trader MK2** zuweisen, **Heimatstation**, **Zielliste** füllen, optional **Quellenliste** (leer = Auto-Source/Marktkauf). Schwellen 20/40/70 (konservativ) oder 25/45/75 (aggressiv). **Bidirektional** nur einschalten, wenn auch von Zielen zurück zu Quellen geliefert werden soll (sonst aus). **Lieferanten-Preisobergrenze** (Standard 90) bei Auto-Source anpassen. Beste für: Produktionsketten, Hub-Logistik, leichte Fabrikversorgung ohne Quellenliste.

### MK4 Versorgung (60-Sekunden-Setup)

*Seit **v0.15.0**.*

Für **Spielerstations-Versorgung** mit MK4-Cache und Live-Suche:

1. **GalaxyTrader MK4 Versorgung** zuweisen.
2. **Heimat** und optional **Zur Heimatstation zuweisen**.
3. **Build-Speicher**- und **Stations**-Priorität.
4. **Abdeckungsentfernung** und Kauf-Distanz.
5. Lieferanten-Priorität und Warenkategorien.

Ideal für: Fabrik-Zulieferung, Hub-Logistik, dedizierte Versorgungsflotten neben umherziehenden Markthändlern.

### MK1 vs MK2 vs MK3 vs MK4

| Anwendungsfall | Wahl |
|---|---|
| Ein-Stations-Verkauf/Lieferung | **MK1** |
| Stationsverbindung | **MK2** |
| Versorgungslogistik für Spielerstationen (Cache + Live-Suche) | **MK4** — *v0.15.0+* |
| Autonomer Galaxie-Handel | **MK3** |
| Autonomer Bergbau mit Lieferung zu Ihren Stationen | **Galaxy Miner** — [Befehlseinstellungen](ship-order-settings/miner.md) |

### Galaxy Miner (60-Sekunden-Setup)

Für **Minenschiffe**, die Werke oder Hubs beliefern: **Galaxy Miner** unter Bergbau zuweisen, **Heimatstation** und/oder **Heimatsektor** setzen, Abbau- und Verkaufsreichweite anpassen, bei vollem Lager optional Überlauf aktivieren. Gleiche Piloten-EP wie bei Händlern. Alle Parameter: [Galaxy Miner — Befehlseinstellungen](ship-order-settings/miner.md).

Siehe [Schiffsbefehls-Einstellungen](ship-order-settings/index.md) für MK4-, MK3-, MK2-, MK1- und Galaxy-Miner-Optionen.

### Flottenkoordination

Bei mehreren Galaxy Tradern: profitable Routen werden gecacht, Schiffe reservieren Trades — **Flottenkoordination** in den [globalen Einstellungen](../management/global-settings.md) eingeschaltet lassen (Standard: an).

Siehe [Flottenkoordination](../features/fleet-coordination.md).

Befehl zuweisen, Heimatbasis setzen, fertig.

### Hilfe?

- [Diagnose-Werkzeug](../features/diagnose-tool.md) — Rechtsklick → GT Diagnose
- [Fehlerbehebung](../help/troubleshooting.md)
- [FAQ](../faq.md)
