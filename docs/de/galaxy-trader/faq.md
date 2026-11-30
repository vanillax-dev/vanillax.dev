---
title: "Häufig gestellte Fragen"
lang: de
original_id: 38
translation_id: 24
original_url: "https://crapcode.dev/de/faq.html"
exported: 2026-10-26
---

Allgemeine Fragen und Antworten zu Galaxy Trader (Händler und Schürfer). Kurze Antworten zu den häufigsten Themen — für Schritt-für-Schritt-Lösungen siehe [Fehlerbehebung](help/troubleshooting.md).

## Erste Schritte

### Welche Schiffsgrößen funktionieren mit Galaxy Trader?

S-, M-, L- und XL-Klassenschiffe — jedes Schiff, das Fracht transportieren kann. Siehe den [Schnellstart-Guide](getting-started/quick-start-guide.md) für die Einrichtung.

### Muss ich einen Piloten zuweisen?

Ja. Schiffe benötigen einen Piloten für autonome Befehle. Ohne Piloten kann das Schiff keine Handelsaufträge ausführen.

### Was ist der Unterschied zwischen MK3, MK2 und MK1?

**MK3** ist der freie Markthändler für Gewinn im ganzen Universum. **MK1** verkauft (und versorgt optional) **eine** Spielerstation. **MK2** gleicht Waren zwischen **Ihren** Quell- und Zielstationen per Lagerschwellen aus. **MK4-Versorgung** kauft am Markt ein, was Ihre Stationen brauchen (MK4-Cache + Live-Suche, Prioritätsregler). MK1 für eine Fabrik, MK2 für Ihr Netz, MK4 für marktbezogene Zulieferung, MK3 für allgemeinen Handel. Siehe [Schiffsbefehls-Einstellungen](getting-started/ship-order-settings/index.md) für Details.

### Gibt es einen Miner-Befehl?

Ja. **Galaxy Miner** (Kategorie Bergbau) baut benötigte Ressourcen ab und liefert zu Ihren Stationen; Piloten sammeln XP wie bei Galaxy-Trader-Händlern. Alle Optionen und Setup: [Galaxy Miner — Befehlseinstellungen](getting-started/ship-order-settings/miner.md). Für Handel statt Bergbau nutzen Sie MK3/MK2/MK1/MK4.

## Handelsverhalten

### Warum sitzt mein Schiff nur untätig herum?

Mögliche Gründe: keine profitablen Routen, **Preisspannen-Filter zu eng** (das Schiff lehnt Angebote außerhalb Ihrer Kauf-/Verkaufsgrenzen ab), zu niedrige Pilotenfertigkeit für Reichweite, schwarze Liste von Sektoren, Warten auf Such-Slot oder Spielergeld unter dem Minimum. Wenn Suchen wiederholt scheitern, lockern Sie die **Handels-Preisbereiche** in den [Globalen Einstellungen](management/global-settings.md) — erhöhen Sie **Verkaufsangebotspreis Max** und senken Sie **Kaufangebotspreis Min**, damit mehr Geschäfte zählen. MK1-Stationsträger haben zusätzlich den Schieberegler **Käufer-Preisspanne** am Befehl; senken Sie ihn, wenn zu wenige Käufer passen. Führen Sie das [Diagnose-Werkzeug](features/diagnose-tool.md) aus (Rechtsklick Schiff → GT Diagnose), um ein klares Urteil zu erhalten.

### Warum handeln alle meine Schiffe dieselbe Ware?

Sie teilen sich einen Cache. Wenn ein Schiff ein gutes Geschäft gefunden hat, übernehmen andere es aus dem gemeinsamen Cache. Die Verteilung von Schiffen auf verschiedene [Heimatsektoren](features/territory-management.md) bringt mehr Vielfalt, da der Cache pro Heimatsektor ist.

### Wie entscheidet das Schiff, was es handelt?

Es scannt alle verfügbaren Angebote in Reichweite, bewertet sie nach Gewinn, Entfernung und anderen Faktoren und wählt die beste Option. Siehe [Wie Handel funktioniert](getting-started/how-trading-works.md) für Details.

### Kann ich einschränken, welche Waren ein Schiff handelt?

Ja. Deaktivieren Sie Auto-Waren und füllen Sie den Warenkorb mit bestimmten Waren in den Schiffsbefehls-Einstellungen. Siehe [Schiffsbefehls-Einstellungen](getting-started/ship-order-settings/index.md).

### Mein Schiff fliegt immer zu denselben zwei Stationen.

Der Handel zwischen diesen Stationen ist wahrscheinlich sehr profitabel. Das Schiff diversifiziert, sobald diese Gelegenheit versiegt, oder Sie passen die Distanz-Strafe in den [Globalen Einstellungen](management/global-settings.md) an.

## EP und Fortschritt

### Wie sehe ich das Level meines Piloten?

Aktivieren Sie die [Schiffsbenennung](features/ship-naming-system.md) in den Globalen Einstellungen — sie zeigt Rang, Level und EP im Schiffsnamen. Sie können auch Rechtsklick auf das Schiff und GT Diagnose über das [Diagnose-Werkzeug](features/diagnose-tool.md) nutzen.

### Was bedeuten die Ränge?

Lehrling (Lv1–2), Kurier (Lv3–5), Lieferant (Lv6–8), Händler (Lv9–11), Kaufmann (Lv12–14), Fernhändler (Lv15+). Siehe [EP-Fortschrittssystem](features/xp-progression-system.md) für die volle Rangfolge.

### Welche Fähigkeiten werden auf welchem Level freigeschaltet?

Level 3+ schaltet mehr Reichweite frei. Level 6+ aktiviert die [Bedrohungserkennung](features/threat-intelligence.md). Level 9+ fügt Gravidar-Intelligenz hinzu. Level 12+ ermöglicht [Auto-Reparatur](features/auto-repair-system.md). Level 15 fügt [Defensive Ausrüstung](features/defensive-equipment.md)-Auffüllung und maximale Reichweite hinzu.

### Mein Pilot braucht Training — was tue ich?

Wenn Auto-Training in den [Globalen Einstellungen](management/global-settings.md) aktiviert ist, fliegt das Schiff automatisch zur nächsten Handelsstation. Andernfalls nutzen Sie „Zum Training schicken“ aus der Flottenverwaltungs-UI — das sucht ebenfalls Handelsstationen — oder docken Sie manuell an Werft, Wharf, Ausrüstungsdock oder Handelsstation; alle qualifizieren sich für Training. Siehe das [Trainingssystem](features/training-system.md) für Details.

## Flottenverwaltung

### Wie viele Schiffe kann ich betreiben?

Es gibt keine feste Obergrenze. Spieler betreiben regelmäßig 50+ Schiffe. Siehe [Performance-Optimierung](help/performance-tuning.md) für Tipps bei größeren Flotten.

### Kann ich Untergebene nutzen?

Ja. Weisen Sie Galaxy Trader MK3 einem Kommandantenschiff zu, dann weisen Sie dem Kommandanten Untergebene zu. Sie erben den Handelbefehl. Siehe [Flottenkoordination](features/fleet-coordination.md).

### Wo ist das Flottenverwaltungs-Panel?

Öffnen Sie es über die obere Leiste oder über das Galaxy Trader-Menü. Siehe [Flottenverwaltung-UI](management/fleet-management-ui.md) für Details.

### Wie versetze ich Hoch-Level-Piloten auf größere Schiffe?

Nutzen Sie **Pilotenaustausch** im Galaxy-Trader-Kontextmenü: **Piloten tauschen (Auswahl)** bei genau zwei markierten Schiffen (beliebige Piloten), **Piloten tauschen (Flotte)** am Flottenkommandanten oder **Piloten tauschen (alle GT-Schiffe)** am Spieler-HQ. Plan prüfen und bestätigen. Die höchststufigen Piloten landen auf den größten Rümpfen (nur klassenübergreifend). Siehe [Pilotenaustausch](features/pilot-exchange.md).

## Fehlerbehebung

### Wie führe ich Diagnosen an einem Schiff durch?

Rechtsklick auf das Schiff und wählen Sie „GT Diagnose“ im Kontextmenü. Das [Diagnose-Werkzeug](features/diagnose-tool.md) prüft alles und gibt klare Urteile.

### Mein Schiff meldet „keine profitablen Routen“ — was tue ich?

Versuchen Sie es in einen belebteren Sektor zu versetzen, die Distanz-Reichweite zu erhöhen oder die Preiseinstellungen in den [Globalen Einstellungen](management/global-settings.md) zu lockern. Das Diagnose-Werkzeug hilft bei der Ursachenanalyse.

### Gibt es Einstellungen, die ich nie ändern sollte?

Die Performance-Einstellungen sollten auf Standard bleiben, es sei denn, Sie betreiben eine große Flotte und haben einen konkreten Grund sie anzupassen. Alles andere können Sie gefahrlos anpassen. Siehe [Performance-Optimierung](help/performance-tuning.md).

### Das Mod scheint Lag zu verursachen. Was soll ich tun?

Siehe [Performance-Optimierung](help/performance-tuning.md). Parallele Live-Suchen senken und Flottenkoordination eingeschaltet lassen, damit Schiffe den Cache nutzen.

*Für weitere Lösungen und Schritt-für-Schritt-Fixes siehe [Fehlerbehebung](help/troubleshooting.md). Für eine vollständige Liste aller Optionen siehe [Vollständige Einstellungsreferenz](complete-settings-reference.md).*
