---
title: "Fehlerbehebung"
lang: de
original_id: 35
translation_id: 27
original_url: "https://crapcode.dev/de/help/troubleshooting.html"
exported: 2026-10-15
---

Häufige Probleme und Lösungen für Galaxy Trader MK3. Für kurze Q&A siehe [FAQ](../faq.md).

## Schiff handelt nicht

**Symptome:** Schiff ist inaktiv.

**Lösung:** 1. [Diagnose-Werkzeug](../features/diagnose-tool.md) ausführen (Rechtsklick → GT Diagnose) 2. In den [Globalen Einstellungen](../management/global-settings.md) **Flottenkoordination** prüfen 3. Heimatbasis prüfen 4. **Min. Spielergeld** prüfen 5. Reichweite des Piloten prüfen 6. Bei leeren Suchen **Handels-Preisbereiche** lockern (Verkaufsangebotspreis Max erhöhen, Kaufangebotspreis Min senken) — MK1 hat zusätzlich **Käufer-Preisspanne** am Befehl

## Schiff fliegt ständig zum Training

**Erklärung:** Pilot hat Stufe 3, 6, 9 oder 12 erreicht – Zertifizierung nötig. Auto-Training ist aktiv.

**Lösung:** Normal – Training abschließen lassen. Zum Verzögern: Auto-Training in den Globalen Einstellungen deaktivieren. Siehe [Trainingssystem](../features/training-system.md).

## Alle Schiffe handeln dieselbe Ware

**Lösung:** Schiffe auf verschiedene [Heimatsektoren](../features/territory-management.md) verteilen. Cache ist pro Heimatsektor. Siehe [Flottenkoordination](../features/fleet-coordination.md).

## Schiff meidet Sektoren („Blacklisted Sector“)

**Erklärung:** [Bedrohungserkennung](../features/threat-intelligence.md) hat Sektoren als gefährlich markiert.

**Lösung:** Sektor-Whitelist am Befehl prüfen oder alle blacklisteten Sektoren in Globalen Einstellungen löschen.

## Schiff hängt bei „Suche nach Trades“

**Lösung:** 1. Suchsperre über das [Diagnose-Werkzeug](../features/diagnose-tool.md) prüfen 2. „Alle Suchsperren freigeben“ in Globalen Einstellungen nutzen 3. Bei anhaltendem Problem [Performance-Optimierung](performance-tuning.md) prüfen

## Schiff repariert nicht

**Ursachen:** Pilot unter Stufe 12, Auto-Reparatur aus, Hülle über Reparaturschwelle, keine Reparaturstation in Reichweite. Siehe [EP-Fortschrittssystem](../features/xp-progression-system.md) und [Auto-Reparatur](../features/auto-repair-system.md).

## Keine Benachrichtigungen

**Lösung:** Benachrichtigungsstufe am Schiff (0 = ruhig) und Berichtsfrequenz in Globalen Einstellungen prüfen. Siehe [Schiffsbefehls-Einstellungen](../getting-started/ship-order-settings/index.md).

## Schiffsname aktualisiert sich nicht

**Lösung:** Schiffsumbenennung in Globalen Einstellungen aktivieren. Siehe [Schiffsbenennung](../features/ship-naming-system.md).

## Mod lädt nicht

**Lösung:** Mod-Ordner prüfen, Mod in Erweiterungen aktivieren, Spiel neu starten. Siehe [Installation](../getting-started/installation.md).

## Performance-Probleme bei großer Flotte

**Lösung:** Siehe [Performance-Optimierung](performance-tuning.md). Parallele Live-Suchen senken und Flottenkoordination eingeschaltet lassen, damit Schiffe den Cache nutzen.

*Weitere Antworten: [FAQ](../faq.md). Alle Einstellungen: [Vollständige Einstellungsreferenz](../complete-settings-reference.md). Support: [Unterstützung](../support.md).*
