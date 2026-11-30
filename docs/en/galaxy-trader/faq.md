---
title: "Frequently Asked Questions"
lang: en
original_id: 24
translation_id: 38
original_url: "https://crapcode.dev/en/faq.html"
exported: 2026-10-26
---

Common questions and answers about Galaxy Trader (traders and miner). Quick answers for the most asked topics — for step-by-step fixes, see [Troubleshooting](help/troubleshooting.md).

## Getting Started

### What ship sizes work with Galaxy Trader?

S, M, L, and XL class ships — any ship that can carry cargo. See the [Quick Start Guide](getting-started/quick-start-guide.md) for setup.

### Do I need to assign a pilot?

Yes. Ships need a pilot for autonomous orders. Without one, the ship cannot execute trades.

### What's the difference between MK3, MK2, and MK1?

**MK3** is a roaming autonomous trader for open-market profit. **MK1** sells (and optionally supplies) for **one** player station. **MK2** balances wares between **your** source and destination lists using storage thresholds. **MK4 Supply** shops the market for inputs your stations need (MK4 cache + live search, class and supplier priority sliders). Use MK1 for a single factory, MK2 for your own network, MK4 for market-fed supply, MK3 for general trading. See [Ship Order Settings](getting-started/ship-order-settings/index.md) for details.

### Is there a miner order?

Yes. **Galaxy Miner** (Mining category) mines needed resources and delivers to your stations, with Galaxy Trader-style pilot XP. Full options and setup: [Galaxy Miner — order settings](getting-started/ship-order-settings/miner.md). Use MK3/MK2/MK1/MK4 when you want trading instead of mining.

## Trading Behavior

### Why is my ship just sitting idle?

Several possible reasons: no profitable routes, **price range filters too tight** (the ship rejects offers outside your buy/sell limits), pilot skill too low for range, blacklisted sectors, waiting for a search slot, or your player money below the minimum. If searches keep failing, try relaxing **Trading Price Ranges** in [Global Settings](management/global-settings.md) — raise **Sell Offer Price Max** and lower **Buy Offer Price Min** so more deals qualify. MK1 station traders also have a **Buyer Price Range** slider on the order; lower it if few buyers match. Run the [Diagnose Tool](features/diagnose-tool.md) (right-click ship → GT Diagnose) to get a clear verdict.

### Why do my ships all trade the same ware?

They share a cache. If one ship found a great deal, others pick it up from the shared cache. Spreading ships across different [home sectors](features/territory-management.md) gives better variety, since the cache is per-home-sector.

### How does the ship decide what to trade?

It scans all available offers in range, scores them by profit, distance, and other factors, then picks the best option. See [How Trading Works](getting-started/how-trading-works.md) for details.

### Can I restrict which wares a ship trades?

Yes. Turn off Auto Wares and fill the Ware Basket with specific wares in the ship order settings. See [Ship Order Settings](getting-started/ship-order-settings/index.md).

### My ship keeps going to the same two stations.

That trade between those stations is probably very profitable. The ship will diversify once that opportunity dries up, or you can adjust the Distance Penalty setting in [Global Settings](management/global-settings.md) to encourage variety.

## XP and Progression

### How do I see my pilot's level?

Enable [Ship Naming](features/ship-naming-system.md) in Global Settings — it shows rank, level, and XP in the ship name. You can also right-click the ship and use GT Diagnose from the [Diagnose Tool](features/diagnose-tool.md) context menu.

### What do the ranks mean?

Apprentice (Lv1–2), Courier (Lv3–5), Supplier (Lv6–8), Trader (Lv9–11), Merchant (Lv12–14), Long-Distance Merchant (Lv15+). See [XP Progression System](features/xp-progression-system.md) for the full progression.

### What abilities unlock at each level?

Level 3+ unlocks more range. Level 6+ activates [threat detection](features/threat-intelligence.md). Level 9+ adds gravidar intelligence. Level 12+ enables [auto-repair](features/auto-repair-system.md). Level 15 adds [Defensive Equipment](features/defensive-equipment.md) restocking and max range.

### My pilot needs training — what do I do?

If Auto Training is on in [Global Settings](management/global-settings.md), the ship will find and fly to the nearest trading station automatically (the system searches for trading stations only). Otherwise, use "Send to Training" from the Fleet Management UI — that also finds trading stations — or manually dock at a shipyard, wharf, equipment dock, or trading station; all of those qualify for training once docked. See the [Training System](features/training-system.md) for details.

## Fleet Management

### How many ships can I run?

There's no hard cap. Players regularly run 50+ ships. See [Performance Tuning](help/performance-tuning.md) for optimization tips at scale.

### Can I use subordinates?

Yes. Assign Galaxy Trader MK3 to a commander ship, then assign subordinates to the commander. They inherit the trading order. See [Fleet Coordination](features/fleet-coordination.md).

### Where is the fleet management panel?

Open it from the top bar or through the Galaxy Trader menu. See [Fleet Management UI](management/fleet-management-ui.md) for details.

### How do I move high-level pilots to larger ships?

Use **Pilot Exchange** from the Galaxy Trader context menu: **Exchange Pilots (selection)** on exactly two selected ships (any pilots), **Exchange Pilots (fleet)** on a fleet commander, or **Exchange Pilots (all GT ships)** at your Player HQ. Review the plan, then accept. Highest-level pilots end up on the largest hulls (cross-class only). See [Pilot Exchange](features/pilot-exchange.md).

## Troubleshooting

### How do I run diagnostics on a ship?

Right-click the ship and select "GT Diagnose" from the context menu. The [Diagnose Tool](features/diagnose-tool.md) checks everything and gives clear verdicts.

### My ship says "no profitable routes" — what do I do?

Try moving it to a busier sector, increasing the distance range, or loosening the price range settings in [Global Settings](management/global-settings.md). The Diagnose Tool can help pinpoint the cause.

### Are there settings I should never change?

The Performance settings should be left at defaults unless you're running a large fleet and have a specific reason to tune them. Everything else is safe to experiment with. See [Performance Tuning](help/performance-tuning.md).

### The mod seems to cause lag. What should I do?

See [Performance Tuning](help/performance-tuning.md). Lower **Max Concurrent Live Searches**, and keep Fleet Coordination on so ships reuse cached trades.

*For more solutions and step-by-step fixes, see [Troubleshooting](help/troubleshooting.md). For a full list of options, see [Complete Settings Reference](complete-settings-reference.md).*
