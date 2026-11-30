---
title: "Complete Settings Reference"
lang: en
original_id: 26
translation_id: 39
original_url: "https://crapcode.dev/en/complete-settings-reference.html"
exported: 2026-10-15
---

This is a quick-reference table for all Galaxy Trader settings. For detailed explanations, see [Global Settings](management/global-settings.md) and [Ship Order Settings](getting-started/ship-order-settings/index.md).

## Per-Ship Settings (Galaxy Trader MK3)

| Setting | Default | Range |
|---|---|---|
| Home Base | Current sector | Sector or Station |
| Max Buy Distance | Skill-based | 0–25 jumps |
| Max Sell Distance | Skill-based | 0–25 jumps |
| Allow Illegal Wares | Off | On/Off |
| Illegal Route Filter | Off | On/Off |
| Blocked Stations | Empty | Station list |
| Idle Parking | Off | On/Off |
| Autoscale | Off | On/Off |
| Ignore Carrier/Aux Ships | Off | On/Off |
| Ignore Build Storage | Off | On/Off |
| Ignore Trade Rules | Off | On/Off |
| Ignore MK1-Supplied Stations | On | On/Off |
| Ignore Player Pricing | Off | On/Off |
| Logbook Entries | On | On/Off |
| Auto Wares | On | On/Off |
| Ware Basket | Empty | Ware list |
| Priority Wares | Empty | Ware list |
| Priority Score % | 150% | 125–300% |
| Sector Whitelist | Empty | Sector list |
| Distance Penalty | 50% | 0–100% |
| Notification Level | 1 | 0–2 |
| Cargo Fill Target | 0% (disabled) | 0–100% |
| Prioritize Player Stations | Off | On/Off |

## Per-Ship Settings (Galaxy Trader MK4 Supply)

*Since v0.15.0.* Market-fed station supply (MK4 cache + live search). Delivery and supplier **priority sliders** (0–10; 0 = disabled) replace legacy on/off toggles. See the [MK4 Supply](getting-started/ship-order-settings/mk4-supply-trader.md) article.

| Setting | Default | Range |
|---|---|---|
| Home | Current sector | Sector or Station |
| Assign to Home Station | On | On/Off |
| Coverage Distance | Skill-based | 1–25 jumps |
| Buy distance (buy leg) | Skill-based | 1–25 jumps |
| Serve Home Only | Off | On/Off |
| Player Supplier Priority | 5 | 0–10 |
| Faction Supplier Priority | 5 | 0–10 |
| Build Storage Priority | 10 | 0–10 |
| Stations Priority | 8 | 0–10 |
| Aux Ships Priority | 0 | 0–10 |
| Carrier Ships Priority | 0 | 0–10 |
| Include Resources / Intermediates / Tradewares | On each | On/Off |
| Auto Wares | On | On/Off |
| Ware Basket | Empty | Ware list |
| Priority Wares | Empty | Ware list |
| Priority Ware Bonus | 1 | 1–10 |
| Max Trades per Cycle | 3 | 1–3 |
| Backtrack Tolerance | 1 | 0–5 |
| Min Cargo Used % | 80 | 10–100 |
| Allow small destination fills | On | On/Off |
| Min Station Storage % | 100 (disabled) | 5–100 |
| Station Whitelist | Empty | Station list |
| Station Blacklist | Empty | Station list |
| Allow Illegal Wares | Off | On/Off |
| Illegal Route Filter | Off | On/Off |
| Idle Parking | Off | On/Off |
| Autoscale | Off | On/Off |
| Ignore Trade Rules | Off | On/Off |
| Ignore MK1-Supplied Stations | On | On/Off |
| Logbook Entries | On | On/Off |
| Sector Whitelist | Empty | Sector list |
| Distance Penalty | 50% | 0–100% |

## Per-Ship Settings (Galaxy Trader MK2 — Distribution Trader)

| Setting | Default | Range | Description |
|---|---|---|---|
| Home Sector | None | Sector | Optional sector anchor for Idle Parking. |
| Destination List | Empty | Station list | Stations to deliver to. Required when Source List is empty (auto-source, v0.15.14+). |
| Source List | Empty | Station list | Stations to pull from. Empty = auto-source (market buy). |
| Home Station | None | Station | Anchor/context station. |
| Min Storage % | 20 | 0–98 | Receiver "needs help" zone. With Bidirectional on, also applies to Source List stations when they receive on reverse runs. See MK2 article. |
| Static Storage % | 40 | 0–99 | Supplier gate — giving station must be above this %. |
| Max Storage % | 70 | 0–100 | Supplier surplus — above this, can supply non-urgent receivers. |
| Bidirectional Mode | Off | On/Off | Scores Source→Dest and Dest→Source. Leave off for one-way Source→Dest only. |
| Auto Wares | On | On/Off |  |
| Ware Basket | Empty | Ware list |  |
| Ignore Offer Settings | Off | On/Off | Internal ware-exchange transfers between your stations. |
| Max Distance | Skill-based | 0–25 jumps | Travel range; auto-source NPC buy search radius. |
| Supplier Price Cap | 90 | 0–200 | NPC buy price ceiling (auto-source and NPC sources; v0.15.14+). 100 = galaxy average; 90 = up to 10% above (default). Lower = more lenient; higher = stricter. |
| Allow Illegal Wares | Off | On/Off |  |
| Illegal Route Filter | Off | On/Off |  |
| Idle Parking | Off | On/Off |  |
| Autoscale | Off | On/Off |  |
| Ignore Trade Rules | Off | On/Off |  |
| Allow Low Volume | Off | On/Off |  |
| Low Volume Floor % | 10 | 1–50 |  |
| Logbook Entries | On | On/Off | Since v0.17.5. Writes MK2 supply lines to the logbook. Assist subordinates inherit it. |
| Fleet Coordination | On | On/Off |  |
| Notification Level | 1 | 0–2 |  |

## Per-Ship Settings (Galaxy Trader MK1 — Station Trader)

| Setting | Default | Range |
|---|---|---|
| Home Station | None (required) | Player station |
| Max Sell Distance | Skill-based | 0–25 jumps |
| Station Supply | Off | On/Off |
| Min Station Storage % | 50% | 10–90% |
| Allow Illegal Wares | Off | On/Off |
| Ignore Trade Rules | Off | On/Off |
| Ware Filter | Empty (auto) | Ware list |
| Sell Cargo Fill Target | 90% | 50–100% |
| Cargo / Profit | Profit (2) | 1–2 |
| Buy Cargo Fill Target | 80% | 50–100% |
| Return Home Between Cycles | Off | On/Off |
| Allow Multi-Trade | On | On/Off |
| Backtrack Tolerance | 1 | 0–5 |
| Min Product Storage % | 0 | 0–100% |
| Illegal Route Filter | Off | On/Off |
| Autoscale | Off | On/Off |
| Logbook Entries | On | On/Off |
| Notification Level | 1 | 0–2 |

## Per-Ship Settings (Galaxy Miner)

| Setting | Default | Range |
|---|---|---|
| Home Station | None | Station |
| Home Position | None | Sector |
| Resource Basket | Ship ware basket | Ware list |
| Blocked Stations | Empty | Station list (sell only) |
| Check Demand First | On | On/Off |
| Allow Illegal Wares | Off | On/Off |
| Illegal Route Filter | Off | On/Off |
| Idle Parking | Off | On/Off |
| Autoscale | Off | On/Off |
| Probe Stock Target | 0 | 0 – deployable cap |
| Mining Drones to Buy | 5 | 0 – unit cap |
| Max Gather Distance | 0 | 0–25 jumps |
| Max Sell Distance | 0 | 0–25 jumps |
| Mine Until % | 90 | 70–100 (since v1.0.1; was Overflow Threshold %) |
| Logbook Entries | On | On/Off |

## Global Settings: XP and Training

| Setting | Default | Range |
|---|---|---|
| Use vanilla XP only | Off | On/Off |
| Automatic Training | On | On/Off |
| XP Multiplier | 100% | 50–200% |
| Commander Bonus Percent | 10% | 0–50% |

*Automatic Training, XP Multiplier, and Commander Bonus appear in the menu only when Use vanilla XP only is Off.*

## Global Settings: Trading Price Ranges

| Setting | Default | Range |
|---|---|---|
| Profit Threshold Base | 100 Cr | 0–500 Cr |
| Min Player Money | 1,000 Cr | 1,000–100,000 Cr |
| Sell Offer Price Max | +20% | -100% to +100% |
| Buy Offer Price Min | -20% | -100% to +100% |
| Isolated: Sell Price Max | +100% | -100% to +100% |
| Isolated: Buy Price Min | -100% | -100% to +100% |
| Fallback: Sell Price Max | +50% | -100% to +100% |
| Fallback: Buy Price Min | -50% | -100% to +100% |

## Global Settings: Fleet Coordination

| Setting | Default | Range |
|---|---|---|
| Enable Fleet Coordination | On | On/Off |
| Cache Dropoff Tolerance | 15% | 0–50% |

## Global Settings: Threat Avoidance

| Setting | Default | Range |
|---|---|---|
| Enable Threat Avoidance | Off | On/Off |
| Hostile Relation Threshold | -20% | -100% to 0% |
| Use Dynamic Blacklist | Off | On/Off |
| Block Enemy Faction Sectors | On | On/Off |
| Blacklist Threat Level | 3 | 1–5 |
| Max Blacklist Detour Jumps | 2 | 0–20 |
| Recreate Blacklist | — | Button |
| Assign to GT Ships | — | Button |

## Global Settings: Auto-Repair

| Setting | Default | Range |
|---|---|---|
| Enable Auto-Repair | On | On/Off |
| Hull Repair Threshold | 95% | 50–99% |

## Global Settings: Notifications

| Setting | Default | Range |
|---|---|---|
| Level-Up Popup Notifications | On | On/Off |
| Simple Report Frequency | 1 min | 0–30 min |
| Comprehensive Report Frequency | 30 min | 0–60 min |

## Global Settings: Ship Modifications

| Setting | Default | Range |
|---|---|---|
| Enable Ship Modifications | Off | On/Off |

*Consortium bonus mods only (since v0.15.17). Requires Trade Consortium PHQ research per tier. Player-installed mods are never touched — see [Ship Modifications](features/ship-modifications.md).*

## Global Settings: Defensive Equipment (Level 15)

| Setting | Default | Range |
|---|---|---|
| Enable Auto-Replenishment | On | On/Off |
| Restock Countermeasures | On | On/Off |
| Restock Defense Drones | On | On/Off |
| Restock Trade Drones | On | On/Off |
| Restock Laser Towers | On | On/Off |
| Restock Repair Drones | On | On/Off |
| Countermeasure Threshold | 50% | 10–100% |
| Unified Capacity Threshold | 70% | 10–100% |
| Equipment Balance Profile | Trading-Focused | 5 profiles |

## Global Settings: Ship Naming

| Setting | Default | Range |
|---|---|---|
| Enable Ship Renaming | Off | On/Off |
| Display XP | On (Suffix) | On/Off + Position |
| Display Rank | On (Suffix) | On/Off + Position |
| Display Level | On (Suffix) | On/Off + Position |
| Display Ship Class | Off (Suffix) | On/Off + Position |
| Display Status | On (Prefix) | On/Off + Position |
| Default Name Source | Model Name | 4 options |
| Custom Blacklist Tag | CB | Prefix for MK3 ships with faction blacklist |
| Naming mode | Legacy | Legacy / Pattern |
| Name Pattern | — | Pattern-mode format string |
| Display Home Sector | Off | On/Off + position |

## Global Settings: Galaxy Miner

| Setting | Default | Range |
|---|---|---|
| Scale Resource Probe Scan by Pilot Level | Off | On/Off |

## Global Settings: Performance

| Setting | Default | Range |
|---|---|---|
| Max Concurrent Live Searches | 1 | 1–10 |
| Max Concurrent Fallback Searches | 1 | 1–10 |
| Max Trades To Return | 20 | 1–100 |
| Max Offers Per Ware | 20 | 5–100 |
| Max Trades Per Ware | 20 | 5–100 |
| Max Offers Per Ware For Matching | 20 | 5–100 |
| Early Exit Threshold | 2,000 | 100–10,000 |
| Search Lock TTL | 600s | 60–7,200s |
| Live Offer Append Chunk Size | 200 | 50–2,000 |
| Batch Chunk Size | 5 | 5–20 |
| Trade Found Signal Delay | 10 ms | 0–1,000 ms |
| Cache Query Chunk Size | 10 | — |
| Cache Query Max Entries | 50 | — |

## Global Settings: Number Format

| Setting | Default | Range |
|---|---|---|
| Format Style | German | German / English |
| Use M Suffix | On | On/Off |
| M Suffix Threshold | 999,999 | 1,000–999,999,999 |
