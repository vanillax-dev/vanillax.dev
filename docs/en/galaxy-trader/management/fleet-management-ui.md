---
title: "Fleet Management UI (in development)"
lang: en
original_id: 20
original_url: "https://crapcode.dev/en/component/content/article/fleet-management-ui71fb.html"
exported: 2026-10-15
---

## Overview

The Fleet Management panel gives you an at-a-glance view of every Galaxy Trader pilot in your fleet. You can see what each ship is doing, how experienced each pilot is, sort and filter the list, perform actions on individual ships, and rename ships.

## How to Open It

Open the Map Menu, then look for the **Galaxy Trader Fleet** button in the sidebar. Click it to open the fleet panel.

## The Pilot Table

The main view is a table showing all registered Galaxy Trader pilots:

| Column | What It Shows |
|---|---|
| Ship ID | The ship's identifier |
| Pilot | Pilot name |
| Ship | Ship type or name |
| Status | Current activity (Trading, Training, Repair, etc.) |
| Rank | Pilot rank title (Apprentice through Long-Distance Merchant) |
| Level | Pilot level (1–15) |
| XP | Current XP and progress toward next level |
| Pilot Profit | Lifetime profit earned by this pilot |
| Ship Profit | Profit earned with the current ship |
| Sector | Current sector location |

Click any column header to sort by that column. Click again to reverse the sort direction. The current sort column shows an arrow indicator.

## Tabs

The panel has three tabs:

### Overview

The default view. Shows the full pilot table with all columns. The footer displays total pilot count, total pilot profit, and total ship profit across the fleet.

### Control

Shows the pilot table with action buttons for each ship. Available actions depend on your Global Settings:

| Action | What It Does |
|---|---|
| Send to Training | Manually sends the pilot to the nearest trading station. Only shown when Auto Training is disabled in Global Settings. Uses the same search as automatic training (trading stations only). See [Training System](../features/training-system.md) for automatic vs manual training. |
| Send to Repair | Manually sends the ship for repairs. Only shown if Auto-Repair is disabled. |
| Force Sell Cargo | Forces the ship to sell whatever cargo it's currently carrying. Useful for clearing stuck cargo. |
| Deregister | Removes the pilot from the Galaxy Trader system. The ship keeps its current order but stops being tracked. |

### Renaming

Lets you set custom names for your ships. Each row shows the ship's current custom name (if any) and a rename button. Click it to open an edit field where you can type a new name, then confirm with "Set" or cancel.

Custom names persist through the Ship Naming System — the custom name becomes the base name, and rank/level/status info is added around it according to your naming configuration.

To clear a custom name and return to the default ship name, use the clear option.

## Footer

At the bottom of the panel: - **Total Pilots** — How many Galaxy Trader pilots are registered - **Total Pilot Profit** — Combined lifetime profit across all pilots - **Total Ship Profit** — Combined profit across all current ship assignments

## Context Menu Actions

When you right-click a Galaxy Trader ship, the context menu (under Galaxy Trader) offers additional actions:

| Action | When Shown | What It Does |
|---|---|---|
| **Trading Academy** | GT-service ships below level 13 (GT XP mode) | Opens paid courses to levels 4, 7, or 13. See [Trading Academy](../features/trading-academy.md). |
| **Cancel Training** | Ship enrolled, queued, training, or on DockAndTrain | Permanently cancels academy or certification training for that ship. See [Trading Academy](../features/trading-academy.md). |
| **GT Diagnose** | Any ship with a GT order | Runs a full diagnostic report. See [Diagnose Tool](../features/diagnose-tool.md). |
| **Exchange Pilots (selection)** | Two or more GT ships selected on the map | Plans pilot swaps for the selected ships only. See [Pilot Exchange](../features/pilot-exchange.md). |
| **Exchange Pilots (fleet)** | Fleet commanders (ships with subordinates) | Plans swaps for the commander and eligible subordinates. Cross-class only; review plan before accepting. See [Pilot Exchange](../features/pilot-exchange.md). |
| **Exchange Pilots (all GT ships)** | Player HQ (headquarters station) | Empire-wide pilot exchange plan for all eligible GT ships. See [Pilot Exchange](../features/pilot-exchange.md). |
| **Promote** | Subordinates only | Reassigns this subordinate to a new commander. Use when you want to split a fleet or promote a ship to commander: first give the new ship a GT order (and optional subordinates), then right-click each subordinate you want to move → Promote → select the new commander. The fleet structure stays correct. |
| **MK3 Faction Blacklist** | MK3 fleet commanders only | Opens the per-ship faction filter to block trading with specific factions. See [Ship Order Settings](../getting-started/ship-order-settings/index.md). |

## Sector Context Menu Actions

Right-click a **sector on the map** (not a ship) for blacklist controls and sector diagnose:

| Action | When Shown | What It Does |
|---|---|---|
| **GT Diagnose** | Any sector | Blacklist report for this sector. See [Diagnose Tool](../features/diagnose-tool.md) and [Threat Intelligence](../features/threat-intelligence.md). |
| **Add blacklist (permanent)** / **Remove blacklist (permanent)** | Any sector | Add when the sector is not pinned, Remove when it is. A sector stays on only one permanent list. |
| **Add whitelist (permanent)** / **Remove whitelist (permanent)** | Any sector | Add when the sector is not pinned, Remove when it is. |
| **Ignore (this threat)** | Any sector | Dismiss the current threat episode without clearing permanent pins. |

## Tips

- The fleet panel shows up to 50 ships at a time.
- Use the sort options to quickly find your most profitable traders, lowest-level pilots, or ships in a specific sector.
- The Control tab is especially useful when Auto Training or Auto-Repair is disabled — it lets you manually trigger these actions.
- Force Sell Cargo is handy when a ship is stuck with cargo it can't sell through normal channels.
- Custom names set in the Renaming tab are used by the Ship Naming System as the base name if "Custom Name" is selected as the name source in Global Settings.

See also: [Ship Naming System](../features/ship-naming-system.md), [XP Progression System](../features/xp-progression-system.md), [Global Settings](global-settings.md)
