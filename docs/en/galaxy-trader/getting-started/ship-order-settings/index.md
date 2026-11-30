---
title: "Ship Order Settings"
lang: en
original_id: 5
translation_id: 30
original_url: "https://crapcode.dev/en/getting-started/ship-order-settings.html"
exported: 2026-10-26
---

This page is a **general overview** of every **Galaxy Trader** order you can assign to a ship (Trade category, plus mining where noted). Orders are listed **by MK number** — MK1 through MK4, then **Galaxy Miner**. Each block is a short summary; defaults, ranges, and detailed behaviour are in the linked order article.

Use the comparison table to pick an order by situation, then open the dedicated article for full settings.

## Galaxy Trader MK1 — Station Trader

One player station: sell to NPCs in range, optionally restock the station, optionally **come home and dock when empty**, and optionally **combine several sales in one trip** when that fills the cargo bay better.

**Full documentation:** [Galaxy Trader MK1 — order settings](mk1-station-trader.md)

## Galaxy Trader MK2 — Distribution Trader

Your own network: move wares to destination stations using storage thresholds, or leave sources empty for **auto-source** (NPC market buy within **Supplier Price Cap**; since **v0.15.14**).

**Full documentation:** [Galaxy Trader MK2 — order settings](mk2-distribution-trader.md)

## Galaxy Trader MK3

Open-market roaming trader: finds profitable buy–sell pairs, uses fleet cache and scheduled live search, earns XP from profit.

**Full documentation:** [Galaxy Trader MK3 — order settings](mk3-galaxytrader.md)

### MK3 Faction Filter (commanders)

For ships running **Galaxy Trader MK3** *as fleet commanders*, the context menu offers a per-ship **Faction Blacklist**. Subordinates inherit it. Details: [MK3 Faction Filter](../../features/mk3-faction-filter.md).

- **Open:** Right-click commander → Galaxy Trader → **MK3 Faction Blacklist**
- **Ship naming:** Optional name prefix (e.g. “CB”) in [Global Settings](../../management/global-settings.md) → Ship Naming → Custom Blacklist Tag.

## Galaxy Trader MK4 Supply

*Since **v0.15.0** (named MK4 Supply since **v0.16.5**).* Buys on the market to feed **your** stations: dedicated MK4 cache + live search, class-priority sliders for delivery targets (stations, build storage, carriers, aux), supplier-priority sliders (player vs faction), optional station whitelist/blacklist, and Min Station Storage %.

**Full documentation:** [Galaxy Trader MK4 Supply — order settings](mk4-supply-trader.md)

## Galaxy Miner

Mining order (Mining category): gathers resources to match station demand, delivers to your targets, optional overflow sell.

**Full documentation:** [Galaxy Miner — order settings](miner.md)

## Shared order options (many orders)

Several settings appear on multiple orders — see each order article for defaults:

- **Autoscale** — Snap jump-distance sliders to the pilot's tier max after mandatory training or [Trading Academy](../../features/trading-academy.md) completion.
- **Idle Parking** — After repeated failed searches, park at home instead of drifting (MK2, MK3, MK4, Miner).
- **Illegal Route Filter** — With illegal wares allowed, legal route in every sector; enforced in flight (all traders + Miner).
- **Blocked Stations** — Station block list on MK3 (buy/sell) and Galaxy Miner (sell only).

## Context menu: Trading Academy

Right-click any GT-service ship → **Trading Academy** for on-demand promotion courses (GT XP mode only). Use **Cancel Training** on a ship that is enrolled, queued, or training to abort permanently. Details: [Trading Academy](../../features/trading-academy.md).

## Which order fits?

| Situation | Order |
|---|---|
| One station: sell output and optionally restock inputs | **MK1** |
| Many own stations: balance stock between sources and destinations | **MK2** |
| General profit trading across the galaxy (NPC market) | **MK3** |
| Supply your factories/stations from the market (cache + live) | **MK4 Supply** *(v0.15.0+)* |
| Autonomous mining for your production chain | **Galaxy Miner** |

## Mimic (subordinates)

With X4’s **Mimic** assignment, subordinates follow their commander’s **default order**. That works for **every Galaxy Trader order** on the commander — **MK1, MK2, MK3, MK4 Supply,** and **Galaxy Miner** — not only MK3 or MK4. Each subordinate gets the **same order type** as the commander and inherits the commander’s parameters (home, lists, distances, ware rules, notifications, and the rest of that order’s settings).

**Setup:** assign the desired Galaxy Trader order to the commander → assign ships as subordinates with **Mimic** → they run the matching order with inherited settings.

**Station-assigned ships:** Ships that are **assigned to a station** as subordinates (X4’s normal station assignment workflow) can still use Galaxy Trader. The mod’s dedicated **Subordinate order access** feature protects **all** Galaxy Trader orders — **MK1, MK2, MK3, MK4 Supply,** and **Galaxy Miner** — so they are not replaced by the game’s default trade routine in that situation. This is separate from **Mimic** under a ship commander; both setups are supported.

## Troubleshooting in one minute

- **No trades:** Check station ownership, MK2 source/destination lists, and trade-rule restrictions.
- **Too few trades:** Widen distance, relax ware filters, confirm demand at destinations.
- **MK2 routes flip-flopping:** Review min / static / max thresholds; with Bidirectional on, Min applies to whoever is receiving (including Source List stations on reverse runs). Defaults are a safe start; leave Bidirectional off for one-way Source→Dest.
- **Still stuck:** [Diagnose Tool](../../features/diagnose-tool.md) on the ship, then [Troubleshooting](../../help/troubleshooting.md).
