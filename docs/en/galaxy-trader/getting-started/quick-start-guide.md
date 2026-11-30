---
title: "Quick Start Guide"
lang: en
original_id: 3
translation_id: 45
original_url: "https://crapcode.dev/en/getting-started/quick-start-guide.html"
exported: 2026-10-26
---

Get your first Galaxy Trader MK3 running in minutes. This guide walks you through the essentials: assigning the order, picking the right settings, and understanding what your trader will do once it's running. No prior mod experience needed.

## Your First Galaxy Trader

### Prerequisites

You need a few things before assigning your first Galaxy Trader order:

- A ship (S, M, L, or XL class trader)
- A pilot assigned to the ship
- Some starting credits (at least a few thousand)

### Step 1: Assign the Order

1. Select your ship
2. Open the order menu
3. Find "Galaxy Trader MK3" under the Trade category
4. Click to assign it

### Step 2: Configure the Basics

The most important settings when starting out:

- **Home Base** — Pick a sector or station as the ship's home. The trader will search for deals within range of this location. A busy sector with lots of stations works best.
- **Max Buy Distance / Max Sell Distance** — How far the ship will travel to find deals. These are limited by pilot skill (new pilots can only go 1–3 jumps, veterans up to 25). Leave at maximum and the game handles the rest.
- **Auto Wares** — Leave this ON. The ship will figure out which wares are profitable. Only turn it off if you want to restrict trading to specific goods.

### Step 3: Let It Run

That's it for the basics. The ship will:

1. Search for profitable trade routes
2. Buy goods at a low price
3. Fly to a buyer and sell at a higher price
4. Earn XP with each completed trade
5. Level up and unlock new abilities over time

### What Happens Next

As the pilot gains experience:

- **Level 3+** — Longer trading range unlocks
- **Level 6+** — Threat detection activates (avoids hostile sectors)
- **Level 9+** — Gravidar intelligence (discovers new stations, updates trade subscription)
- **Level 12+** — Auto-repair (fixes hull damage automatically)
- **Level 15** — Master Trader rank, defensive equipment restocking, maximum range

### Tips for Getting Started

- Start with 2–3 ships in different sectors. This gives them different home markets and reduces competition between your own traders.
- Leave most settings at their defaults. The mod is designed to work well out of the box.
- Open the Global Settings menu (ESC → Extension Options → Galaxy Trader MK3: Global Settings) to configure fleet-wide options like notifications, auto-repair thresholds, and ship naming.
- The pilot's rank appears in the ship name if you enable Ship Naming in Global Settings. It's a great way to see progress at a glance.
- If a ship seems idle, give it time. New pilots need a few minutes to find their first route, and busy sectors can take longer to evaluate.

### The MK1 Station Trader (60-Second Setup)

If you own stations and want a dedicated station trader instead of a roaming trader:

1. Assign **Galaxy Trader MK1** from the Trade category
2. Set **Home Station** (must be player-owned)
3. Set **Max Sell Distance** (pilot skill limits range)
4. Decide whether to enable **Station Supply** (buy resources for the station)
5. Leave most values at default

MK1 sells your station's products to NPC buyers and optionally tops up resources. Optional: **Return Home Between Cycles** docks at home when the bay is empty before the next job; **Allow Multi-Trade** can combine up to three sales on one trip when that fills the hold better. See [Galaxy Trader MK1 — order settings](ship-order-settings/mk1-station-trader.md). Best for: production stations needing steady sell-out, early-mid game station logistics.

### The MK2 Distribution Trader (60-Second Setup)

*Auto-source and Supplier Price Cap since **v0.15.14**.*

If you have multiple stations and want to balance wares between them:

1. Assign **Galaxy Trader MK2** from the Trade category
2. Set **Home Station** (anchor/context)
3. Fill **Destination List** (stations to deliver to)
4. Optionally fill **Source List** (leave empty for auto-source market buy)
5. Keep defaults for **Min/Static/Max Storage** initially
6. Enable **Bidirectional** only if you want Dest→Source balancing (classic mode only; leave off for one-way Source→Dest)

Auto-source: skip step 4 and tune **Supplier Price Cap** (default 90) if needed. Starter thresholds: 20 / 40 / 70 (conservative) or 25 / 45 / 75 (aggressive). Best for: multi-station production chains, hub-and-spoke logistics, lightweight factory feed without a source list.

### The MK4 Supply Trader (60-Second Setup)

*Since **v0.15.0**.*

For **player station supply** using the MK4 cache and live search:

1. Assign **GalaxyTrader MK4 Supply** from Trade.
2. Set **Home** and optional **Assign to Home Station**.
3. Set **Build Storage** and **Stations** priorities (defaults work for most factories).
4. Tune **Coverage Distance** and buy distance.
5. Adjust supplier priorities and ware categories.

Best for: factory feeds, stocking player hubs, dedicated supply fleets alongside roaming market traders.

### MK1 vs MK2 vs MK3 vs MK4 at a Glance

| Use case | Pick |
|---|---|
| One station seller/supplier | **MK1** |
| Inter-station balancing network | **MK2** |
| Station output to NPC market focus | **MK1** |
| Player logistics between many own stations | **MK2** |
| Supply-focused trading for player stations (cache + live search) | **MK4** — *v0.15.0+* |
| General autonomous trading across the galaxy | **MK3** |
| Autonomous mining deliveries to your stations | **Galaxy Miner** — [order settings](ship-order-settings/miner.md) |

### Galaxy Miner (60-Second Setup)

For **mining ships** feeding your factories or hubs: assign **Galaxy Miner** from the Mining category, set **Home Station** and/or **Home Sector**, tune gather and sell distance, and use overflow options if stations get full. Same pilot XP path as traders. Full parameter list: [Galaxy Miner — order settings](ship-order-settings/miner.md).

See [Ship Order Settings](ship-order-settings/index.md) for a full breakdown of all settings for MK4, MK3, MK2, MK1, and Galaxy Miner orders.

### Fleet Coordination

When you have multiple Galaxy Traders running, they automatically coordinate:

- Profitable routes get cached and shared between ships
- Ships reserve trades before executing them, so two ships don't race for the same deal
- Keep **Fleet Coordination** enabled in [Global Settings](../management/global-settings.md) (on by default) so the cache and reservations work fleet-wide

See [Fleet Coordination](../features/fleet-coordination.md) for details.

You're ready to go. Assign the order, set a home base, and let your pilot work. Check back in an hour and you'll likely see credits rolling in and experience gains stacking up.

### Need Help?

- [Diagnose Tool](../features/diagnose-tool.md) — Right-click a ship and select "GT Diagnose" for a full health check
- [Troubleshooting](../help/troubleshooting.md) — Common issues and fixes
- [Frequently Asked Questions](../faq.md) — Answers to frequently asked questions
