---
title: "Diagnose-Werkzeug"
lang: de
original_id: 36
translation_id: 22
original_url: "https://crapcode.dev/de/features/diagnose-tool.html"
exported: 2026-10-15
---

## Was es ist

Das Diagnose-Werkzeug ist ein eingebauter Gesundheitscheck für jedes Galaxy Trader-Schiff. Es prüft alles am aktuellen Zustand des Schiffs – Befehl, Konfiguration, Cache, Suchergebnisse, Blacklists und mehr – und liefert eine klare Bewertung.

## So nutzen Sie es

1. Rechtsklick auf ein Schiff mit Galaxy Trader-Befehl.
2. Galaxy Trader im Kontextmenü öffnen.
3. GT Diagnose auswählen.
4. Ein detaillierter Bericht öffnet sich.

## Sektor-Blacklist-Diagnose (Karte)

Zusätzlich gibt es **GT Sektor-Diagnose** für **Sektoren**: Rechtsklick auf einen Sektor auf der Karte → Galaxy Trader → **GT Sektor-Diagnose**. Der Bericht zeigt, warum ein Sektor gesperrt ist (oder hängen geblieben ist), verfolgte Feinde und alle permanenten Schwarz-/Weißlisten-Pins. **Clear Orphans + Resync** behebt hängende Auto-Blacklist-Einträge. Im selben Menü: **Sperrliste hinzufügen/entfernen (dauerhaft)**, **Freigabeliste hinzufügen/entfernen (dauerhaft)**, **Ignorieren (diese Bedrohung)**. Der Eintrag zeigt Hinzufügen oder Entfernen, je nachdem ob der Sektor schon gepinnt ist. Details: [Bedrohungserkennung](threat-intelligence.md).

## Bericht verstehen

Der Bericht enthält: Verdict (Zusammenfassung), Schiffsstatus, Konfiguration (Flags: Illegale Waren, Illegaler Routenfilter, Handelsregeln ignorieren, Baulager ignorieren, Träger/Aux ignorieren, MK1-versorgte Stationen ignorieren), Cache-Status, Suchergebnisse und mehr. Typische Muster: TRADES AVAILABLE (alles ok), ALL REJECTED (Trades gefunden aber abgelehnt), NO OFFERS (keine Angebote in Reichweite).

## Tipps

Führen Sie das Diagnose-Werkzeug aus, wenn ein Schiff festzustecken scheint – es zeigt meist genau das Problem.
