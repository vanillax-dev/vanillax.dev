---
title: "Global Settings"
lang: en
original_id: 19
translation_id: 32
original_url: "https://crapcode.dev/en/management/global-settings.html"
exported: 2026-10-15
---

The Global Settings menu controls fleet-wide behavior for all your Galaxy Trader ships. Access it from the game menu via **ESC → Extension Options → Galaxy Trader MK3: Global Settings**. Changes apply immediately to every ship in your trading fleet.

## XP and Training

By default, Galaxy Trader uses its own pilot progression (levels, training exams, and trade-range unlocks). Turn on **Use vanilla XP only** if you want pilots to advance using the game’s normal **piloting** skill instead; in that mode the Galaxy Trader XP multiplier, commander XP share, and automatic training controls below are hidden in the menu because they only apply to GT progression.

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Use vanilla XP only | Off | On/Off | Uses the game’s pilot **piloting** skill and turns off Galaxy Trader’s own XP progression and level caps. Jump-range limits on trader orders follow vanilla skill (up to 25 jumps) and your order sliders — not GT tier caps. Level-up popups and GT XP awards are disabled. |
| Automatic Training | On | On/Off | When On, ships automatically fly to the nearest trading station when pilots reach level 3, 6, 9, or 12. When Off, use "Send to Training" from the Fleet Management UI to trigger training manually. See [Training System](../features/training-system.md) for automatic vs manual options. (Shown only when **Use vanilla XP only** is Off.) |
| XP Multiplier | 100% | 50–200% | Speeds up or slows down how fast pilots gain experience. At 200%, pilots level twice as fast. (Shown only when **Use vanilla XP only** is Off.) |
| Commander Bonus Percent | 10% | 0–50% | When a subordinate completes a trade, this percentage of their XP also goes to the commander pilot. (Shown only when **Use vanilla XP only** is Off.) |

## Trading Price Ranges

| Setting | Default | What It Does |
|---|---|---|
| Profit Threshold Base | 100 Cr | Minimum profit per trade at Level 15 for a medium-sized ship. This scales with pilot level and ship cargo capacity. |
| Min Player Money | 1,000 Cr | Ships won't search for trades if your account drops below this amount. Protects your cash reserves. |
| Sell Offer Price Max | +20% | Maximum relative price when buying from stations. Higher values accept more expensive offers. New games / Reset Defaults use this; existing saves keep their saved values. |
| Buy Offer Price Min | -20% | Minimum relative price when selling to stations. Lower values accept cheaper offers. New games / Reset Defaults use this; existing saves keep their saved values. |
| Isolated: Sell Price Max | +100% | Price range override for ships stuck in a single sector. |
| Isolated: Buy Price Min | -100% | Price range override for isolated ships. |
| Fallback: Sell Price Max | +50% | Price range for last-resort searches when normal search finds nothing. New games / Reset Defaults use this; existing saves keep their saved values. |
| Fallback: Buy Price Min | -50% | Fallback minimum buy price. New games / Reset Defaults use this; existing saves keep their saved values. |

The price range settings control how aggressively your ships search for deals. The defaults accept all offers. Tightening these ranges means ships are pickier about prices but may find fewer trades.

## Fleet Coordination

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Fleet Coordination | On | On/Off | Master toggle for fleet-wide trade sharing and coordination. |
| Cache Dropoff Tolerance | 15% | 0–50% | Maximum ROI decline from the cached value before a cached trade is rejected. Prevents ships from executing trades that have become unprofitable since they were cached. |

## Threat Avoidance System

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Threat Avoidance | Off | On/Off | Master toggle. When enabled, pilots (Level 6+) detect hostile ships and avoid dangerous sectors. |
| Hostile Relation Threshold | -20% | -100% to 0% | Only factions with relations at or below this value are considered threats. |
| Use Dynamic Blacklist | Off | On/Off | Automatically blacklists dangerous sectors (threat level 3+). |
| Block Enemy Faction Sectors | On | On/Off | Automatically blacklists all sectors owned by enemy factions. |
| Blacklist Threat Level | 3 | 1–5 | Minimum threat level required to blacklist a sector. |
| Max Blacklist Detour Jumps | 2 | 0–20 | Extra jumps allowed when routing around blacklisted sectors, compared to the shortest path without the blacklist. 0 = no detours (skip trades that need a bypass). Escape from a blacklisted sector is not limited. Default 2. |
| Recreate Blacklist | — | Button | Manually rebuilds the entire threat avoidance blacklist from scratch. |
| Assign to GT Ships | — | Button | Manually assigns the current dynamic blacklist to all GT fleet commander ships. Subordinates inherit from their commander. Use when you enable or change threat settings and want the blacklist applied to all commanders. |

## Auto-Repair System

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Auto-Repair | On | On/Off | Ships automatically fly to a repair station when hull drops below threshold. |
| Hull Repair Threshold | 95% | 50–99% | Hull percentage that triggers automatic repair. |
| Minimum Pilot Level | 12 | — | Only pilots at this level or higher can use auto-repair. Not configurable (Level 12 is the unlock point). |

## Notifications

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Level-Up Popup Notifications | On | On/Off | Popup when pilots level up. Disable to reduce notification noise. |
| Simple Report Frequency | 1 min | 0–30 min | How often popup notifications appear. Set to 0 to disable. |
| Comprehensive Report Frequency | 30 min | 0–60 min | How often detailed logbook entries are written. Set to 0 to disable. |

## Ship Modifications

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Ship Modifications | Off | On/Off | Automatically installs Trade Consortium hull and engine **bonuses** from pilot level and ship class when the matching PHQ research is complete. Off by default. **No penalty mods** (since v0.15.17). **Player-installed mods are never touched.** Remove the Galaxy Trader default order before fitting your own mods. Details: [Ship Modifications](../features/ship-modifications.md). |

## Defensive Equipment Auto-Replenishment (Level 15)

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Auto-Replenishment | On | On/Off | Master Traders (Level 15) automatically restock defensive equipment at stations. |
| Restock Countermeasures | On | On/Off | Restock countermeasure charges (all ship sizes). |
| Restock Defense Drones | On | On/Off | Restock defense drones (L/XL ships only). |
| Restock Trade Drones | On | On/Off | Restock trade drones (L/XL ships only). |
| Restock Laser Towers | On | On/Off | Restock laser towers (all ship sizes). |
| Restock Repair Drones | On | On/Off | Restock repair drones (L/XL ships only). |
| Countermeasure Threshold | 50% | 10–100% | Restock when countermeasures drop below this percentage. |
| Unified Capacity Threshold | 70% | 10–100% | Restock when total deployable capacity drops below this percentage (drones, towers). |
| Equipment Balance Profile | Trading-Focused | 5 profiles | How unified capacity is distributed between equipment types. Click to cycle: Balanced → Defensive → Trading-Focused → Heavy Defense → Tower Support. |

## Galaxy Miner (Global Settings)

Shown only when **Use vanilla XP only** is Off.

| Setting | Default | What It Does |
|---|---|---|
| Scale Resource Probe Scan by Pilot Level | Off | When on, resource probe scan wait scales from full scan time at level 1 down to 5 seconds at level 15 (only if base scan time exceeds 5s). |

## Ship Naming Configuration

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Ship Renaming | Off | On/Off | Master toggle for dynamic ship names showing pilot info. Turning it off restores each Galaxy Trader ship's stored original name. |
| Display XP | On | On/Off + Prefix/Suffix | Show XP value in ship name. Click to toggle, right-click to switch between prefix and suffix position. |
| Display Rank | On | On/Off + Prefix/Suffix | Show rank title (Apprentice, Courier, etc.). |
| Display Level | On | On/Off + Prefix/Suffix | Show pilot level number. |
| Display Ship Class | Off | On/Off + Prefix/Suffix | Show ship size class (S, M, L, XL). |
| Display Status | On | On/Off + Prefix/Suffix | Show current activity (Trading, Training, Repair, etc.). |
| Default Name Source | Model Name | 4 options | Base name for ships. Click to cycle: Model Name → Type Name → Model Base → Custom Name. |
| Naming mode | Legacy | Legacy / Pattern | **Pattern** (GT XP only) uses a custom **Name Pattern** with {TOKEN} placeholders instead of individual prefix/suffix toggles. Saves with Pattern active revert to Legacy if you enable vanilla XP only. |
| Name Pattern | — | Text | Format string in Pattern mode (e.g. *{OPSTATE} {STATUS} {MODEL} ({RANK} {LVL_LABEL} XP:{XP})*). Menu shows a placeholder legend. |
| Display Home Sector | Off | On/Off + Prefix/Suffix | Shows the ship's GT order home sector in the name; refreshes when home changes. |

## Ship State Naming

Customize the abbreviations used for each ship state in the name display:

| State | Default | What It Means |
|---|---|---|
| Trading | TD | Ship is actively trading |
| Training | TR | Pilot is at a training station |
| Repair | RP | Ship is being repaired |
| Resupply | RS | Restocking equipment |
| Maintenance | MT | General maintenance |
| Escape | ES | Fleeing hostile territory |
| Reroute | RR | Finding alternative route |
| Clearance | CL | Clearing cargo |
| Unreachable | UR | All profitable routes blocked by blacklist or path restrictions |
| Pilot Exchange | PE | Docking or swapping pilots during [Pilot Exchange](../features/pilot-exchange.md) |
| Blocked | BL | Route is blocked |
| Fallback | FB | Using fallback search |
| Isolated | IS | Stuck in a single sector |
| Idle | ID | Not currently active |
| Custom Blacklist | CB | MK3 ship affected by faction blacklist (see [Ship Order Settings](../getting-started/ship-order-settings/index.md)) |

## Performance

These settings control how the trade search system operates. The defaults work well for most fleets. Only adjust these if you're running very large fleets (50+ ships) or experiencing performance issues.

See [Performance Tuning](../help/performance-tuning.md) for detailed guidance on these settings.

## Number Format

| Setting | Default | Options | What It Does |
|---|---|---|---|
| Format Style | German | German / English | Number formatting. German: 123.456,78. English: 123,456.78. |
| Use M Suffix | On | On/Off | Abbreviate large numbers with "M" (e.g., 1.5M instead of 1,500,000). |
| M Suffix Threshold | 999,999 | 1,000–999,999,999 | Numbers above this value get the M suffix. |

## Maintenance and Diagnostics

These are action buttons for fleet maintenance:

| Button | What It Does |
|---|---|
| Reset Profit Statistics | Zeros out all lifetime profit tracking for all pilots and ships. |
| Clear All Blacklisted Sectors | Removes sectors Galaxy Trader blacklisted on its own. Sectors you pinned, and sectors you added yourself, stay on the list. |
| Reset All Settings to Defaults | Resets every global setting back to its default value. Debug logging is preserved. |
| Clear Trade Cache | Wipes the trade cache for all home sectors. Ships will perform fresh searches. |
| Release All Search Locks | Frees stuck search locks. Use if ships are stuck on "Searching for trades." |
| Clear Fleet Reservations | Removes all active trade reservations. Use if ships seem stuck waiting for reserved trades. |
| Dump Trade Hub Status | Writes a snapshot of the trade hub (queues, active searches) to the debug log. |
| Dump Trade Cache (FULL) | Writes every cached trade entry to the debug log. Can be very large. |

The Debug Logging toggle at the top of this section must be enabled for the Dump buttons to produce output.
