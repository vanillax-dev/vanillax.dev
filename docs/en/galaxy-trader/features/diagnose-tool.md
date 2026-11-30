---
title: "Diagnose Tool"
lang: en
original_id: 22
translation_id: 36
original_url: "https://crapcode.dev/en/features/diagnose-tool.html"
exported: 2026-10-15
---

## What It Is

The Diagnose Tool is a built-in health check you can run on any Galaxy Trader ship. It inspects everything about the ship's current state — its order, configuration, cache, search results, blacklists, reservations, and more — then gives you a clear verdict explaining what's happening and what you can do about it.

It's the single best tool for answering the question: "Why isn't this ship trading?"

![ingame diag](../../../assets/images/galaxy-trader/ingame-diag.png)

## How to Use It

1. Right-click any ship that has a Galaxy Trader order assigned
2. Open the **Galaxy Trader** section in the context menu
3. Select **GT Diagnose**
4. A detailed report opens in a scrollable window

The report takes a few seconds to generate because it performs a full diagnostic scan, including a live search of available trades.

**Other context menu actions:** The same Galaxy Trader menu offers **Trading Academy** (see [Trading Academy](trading-academy.md)), **Pilot Exchange** (selection, fleet, or all GT ships at HQ — see [Pilot Exchange](pilot-exchange.md)), **Promote** (for subordinates), and **MK3 Faction Blacklist** (for MK3 commanders). See [Fleet Management UI (IN DEV)](../management/fleet-management-ui.md) for details.

## Sector blacklist diagnose (map)

There is a **second** GT Diagnose entry for **sectors**, not ships. Right-click a sector on the map → **Galaxy Trader** → **GT Diagnose**.

It answers: "Why is this sector blacklisted (or stuck)?" The report shows a verdict, whether the sector is on the GT fleet travel blacklist, threat intel, tracked hostiles, and every permanent blacklist/whitelist pin in your save. Use **Clear Orphans + Resync** if hostiles are gone but the sector still blocks routes.

From the same menu you can pin sectors with **Add blacklist (permanent)** or **Add whitelist (permanent)**. The entry says **Remove** when that sector is already pinned. **Ignore (this threat)** dismisses the current episode. Full details: [Threat Intelligence](threat-intelligence.md).

## Understanding the Report

The report is organized into sections. Each row shows a check name, a status (PASS, WARN, FAIL, or INFO), and details. Here's what each section covers.

### Verdict (Top of Report)

The very first thing you see is the verdict — a summary of the ship's situation. This tells you the root cause at a glance:

- **TRADES AVAILABLE** (PASS) — The ship has valid trades it can execute. Everything is working.
- **ALL REJECTED** (FAIL) — Trades were found but all failed validation. The detail tells you the main rejection reason (profit too low, docking denied, path blocked, etc.).
- **NO OFFERS** (FAIL) — No buy or sell offers were found in range at all.
- **BLOCKED: Money gate** (FAIL) — Your credit balance is below the minimum configured in Global Settings.
- **CRITICAL: No home sector** (FAIL) — The ship has no home base assigned.
- **CLEARANCE OK / STUCK** — The ship has cargo and is trying to sell it (clearance mode).

Below the verdict, you'll see numbered suggestions for what to try.

### Ship State

Basic information about the ship:

- Ship ID, name, pilot, skill level
- Whether the Galaxy Trader order is active (PASS/FAIL)
- Ship size class
- Current sector and home sector
- Cargo capacity and current fill level
- Registration status
- Current activity (Trading, Training, Repair, Escape, etc.)
- Blacklist status for the current and home sectors
- Profit threshold and minimum ROI for this ship

### Configuration

The ship's order parameters:

- Max buy and sell distance (in jumps)
- Effective maximum distance
- Flags: Allow Illegal, Illegal Route Filter, Active Trade Policy (in-flight illegal route snapshot), Autoscale, Idle Parking, Ignore Trade Rules, Ignore Build Storage, Ignore Carrier/Aux, Ignore MK1-Supplied Stations
- Ware basket (all wares or restricted list)

### Ware Filter

If ware filtering is active:

- Number of blacklisted wares
- Number of whitelisted wares
- Dangerous ware handling policy

### Scheduler State

The ship's position in the search system:

- Queue status (not queued, in queue, or STALE if waiting too long)
- Processing lock status
- Home sector refresh lock
- Live search cooldown timer

### Cache State

The trade cache for this ship's home sector:

- Whether the cache exists and how many entries it has
- Up to 20 individual cache entries showing: ware, buy station, sell station, profit, ROI, and age
- Number of unique wares in cache
- Expired entries count
- Whether this ship appears in any "failed ships" lists

### Search Summary

Results of a live search performed during diagnosis:

- Sectors in range, total sell offers, total buy offers
- Per-sector breakdown of available offers
- Total pairs evaluated and how many passed all checks
- The best passing trade pair (ware, route, profit, ROI)
- Rejection breakdown: how many pairs were rejected and why (no profit, below threshold, docking denied, path blocked, etc.)

### Pair Details

Individual trade pairs from the search, showing route, profit, ROI, and rejection reason for each one. Useful for understanding exactly why specific trades were accepted or rejected.

### Clearance (Cargo Mode)

If the ship has cargo, this section shows:

- What wares are in the hold
- For each ware: potential buyers, their prices, demand, and whether the sale is viable
- Why specific buyers were rejected (wrong faction, docking denied, etc.)

### Reservations and Fleet

Fleet coordination status:

- Active trade reservations (which ships claimed which trades)
- Total and active reservation counts
- Ships with active trade orders
- Total Galaxy Trader ships in the fleet
- How many ships share this ship's home sector (a warning appears if more than 5)

### Failed Sector Pairs

Sector pairs that recently failed for this ship, with age information. Helps identify persistent routing problems.

## Common Diagnose Patterns

**"ALL REJECTED: Below Profit Threshold"** — Trades exist but don't meet the minimum profit. Try lowering the Profit Threshold Base in Global Settings, or widening the price ranges.

**"ALL REJECTED: Path Blocked"** — The ship can't reach the trade stations. Check blacklisted sectors, faction relations, and whether gates are accessible.

**"NO OFFERS"** — No stations in range have relevant offers. Increase the ship's max buy/sell distance, or move it to a busier home sector.

**"Cache State: 0 entries"** — The cache for this home sector is empty. This is normal for a ship that just started — the first live search will populate it.

**"Queue Status: STALE"** — The ship has been waiting in the search queue too long. Try releasing search locks from Global Settings.

**"Ships In Same Home Sector: 8 (WARN)"** — Too many ships sharing one home sector. Consider spreading some to a different home base.

## Tips

- Run the Diagnose Tool whenever a ship seems stuck or idle — it usually tells you exactly what's wrong.
- The rejection breakdown in the Search Summary is especially useful. If most pairs fail for the same reason, that points you directly to the problem.
- The report captures a snapshot. If the ship's situation changes (new offers appear, blacklist clears), run it again for fresh results.
- Share the Diagnose output when reporting issues — it contains everything needed to understand the ship's state.
