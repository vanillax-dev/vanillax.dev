---
title: "Threat Intelligence"
lang: en
original_id: 13
translation_id: 50
original_url: "https://crapcode.dev/en/features/threat-intelligence.html"
exported: 2026-10-15
---

Danger detection and escape routes

## Overview

Starting at Level 6, your traders gain the ability to detect hostile ships and avoid dangerous sectors. The Threat Intelligence system monitors faction relations and sector safety to keep your fleet out of harm's way.

This feature is controlled by the Threat Avoidance toggle in Global Settings. It is off by default — enable it when you want traders to actively avoid threats. With Threat Avoidance on but **Use Dynamic Blacklist** off, ships still detect hostiles and send alerts; they do not write fleet blacklist entries from those detections.

## How It Works

When Threat Avoidance is enabled, your Level 6 and higher pilots:

- Monitor faction relations along their trade routes
- Detect hostile ships in the sectors they travel through
- Avoid sectors that have been flagged as dangerous
- Reroute around blacklisted areas to find safer paths
- Send escape notifications if they encounter threats mid-route

## Sector Blacklisting

The blacklist is the core of the threat system. Sectors get blacklisted when they are considered too dangerous for trading.

**Dynamic Blacklist:** When enabled, sectors with a threat level of 3 or higher (configurable) are automatically blacklisted. Only **combat ships** (fight purpose) can add sectors — civilian traders detecting hostiles no longer blacklist sectors themselves (fleet warnings still apply). The system tracks hostile encounters and updates the blacklist as conditions change.

**Enemy Faction Sectors:** When enabled, all sectors owned by enemy factions are automatically blacklisted.

**Manual Override:** The Sector Whitelist on each ship's order lets you exempt specific sectors from blacklisting. If a sector is on the whitelist, the ship will trade there regardless of threat status.

**Player Defense Stations:** Building a defense station (player-owned) in a sector can clear that sector from the threat blacklist. When the system detects a player defense station in a blacklisted sector, the sector is re-evaluated and may be removed from the blacklist so your traders can resume using it.

## Sector context menu (map)

Right-click any **sector on the map** and open **Galaxy Trader**. These actions control the fleet travel blacklist and the current threat episode for that sector (they are separate from the per-ship **Sector Whitelist** on individual orders):

| Action | What it does |
|---|---|
| **GT Diagnose** | Opens a blacklist report for this sector: verdict, whether it is on the GT fleet blacklist, threat intel, tracked hostiles, and all permanent pins galaxy-wide. Use **Clear Orphans + Resync** in the panel if a sector stayed blacklisted after hostiles were gone. The full report is also written to the game log. |
| **Add blacklist (permanent)** / **Remove blacklist (permanent)** | Shows Add when the sector is not pinned, Remove when it is. A sector stays on only one of the two lists, so adding it here removes a permanent whitelist pin. |
| **Add whitelist (permanent)** / **Remove whitelist (permanent)** | Shows Add when the sector is not pinned, Remove when it is. This sector is never auto-blacklisted while the pin is on, and the current auto-blacklist for it is cleared. Adding it here removes a permanent blacklist pin. |
| **Ignore (this threat)** | Dismisses the **current** threat episode for this sector (same idea as removing the sector from the empire blacklist UI). Does **not** remove permanent blacklist or whitelist pins. The same hostiles will not re-blacklist the sector until a genuinely new enemy appears. |

Permanent pins apply across your save. Per-ship **Sector Whitelist** on a trader order only exempts ships that use that order setting (subordinates inherit it from their commander) — not the whole save.

## Settings

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Threat Avoidance | Off | On/Off | Master toggle for the entire threat system |
| Hostile Relation Threshold | -20% | -100% to 0% | Factions with relations at or below this value are treated as hostile |
| Use Dynamic Blacklist | Off | On/Off | Automatically blacklist sectors with high threat levels |
| Block Enemy Faction Sectors | On | On/Off | Blacklist all sectors owned by enemy factions |
| Blacklist Threat Level | 3 | 1–5 | Minimum threat level to trigger blacklisting |
| Max Blacklist Detour Jumps | 2 | 0–20 | Extra jumps allowed when routing around blacklisted sectors vs the shortest path without the blacklist. 0 = no detours (skip those trades). Escape from a blacklisted sector is not limited. |

The Recreate Blacklist button in Global Settings rebuilds the entire blacklist from scratch. Use it if the blacklist has become stale or incorrect.

## Threat Response

When a ship encounters a threat:

1. The sector is evaluated against the blacklist and threat data
2. If dangerous, the ship avoids or leaves the sector
3. The ship searches for alternative routes to complete its trade
4. If no safe route exists, the ship may enter isolated trading mode (trading only within its current sector)
5. Escape notifications are sent to keep you informed

## Interaction with Other Systems

- **Fleet Coordination:** Threat data is shared across the fleet. If one ship flags a sector as dangerous, all ships can benefit.
- **Auto-Repair:** Ships damaged in hostile encounters automatically seek repair once pilots reach Level 12.
- **Defensive Equipment:** Level 15 pilots restock countermeasures and drones to stay prepared.

## Tips

- Start with Threat Avoidance disabled while your fleet is small and you are learning. Enable it once you have ships operating in dangerous territory.
- The Hostile Relation Threshold determines how unfriendly a faction needs to be before it is considered a threat. The default of -20% is a reasonable starting point.
- If ships are avoiding too many sectors, raise the Blacklist Threat Level or narrow the Hostile Relation Threshold.
- Check **GT Diagnose** on a ship to see blacklist status for that ship's sectors, or right-click a sector on the map and run **GT Diagnose** there for the full blacklist report.
