---
title: "Pilot Exchange"
lang: en
original_id: 21
translation_id: 37
original_url: "https://crapcode.dev/en/features/pilot-redistribution.html"
exported: 2026-10-15
---

## Overview

**Pilot Exchange** helps you put your best pilots on your largest ships. The planner matches pilot level to ship class (highest level on the biggest hulls) and only proposes **cross-class** swaps that avoid performance penalties. You review the plan in an overlay — similar to the Trading Academy — and confirm before any ship moves.

This replaces the old one-click *Redistribute Pilots* action. All pilot reassignment now goes through Pilot Exchange.

## How to Start

Open the **Galaxy Trader** section in the context menu. Which action appears depends on what you right-click and what is selected on the map:

| Menu action | When it appears | Scope |
|---|---|---|
| **Exchange Pilots (selection)** | Exactly two of your ships are selected on the map | Those two ships, including ships that are not in Galaxy Trader service. The ship you are flying is never included. |
| **Exchange Pilots (fleet)** | A fleet commander with subordinates (and fewer than two map-selected GT ships) | Commander plus all eligible subordinates in that fleet |
| **Exchange Pilots (all GT ships)** | Your Player HQ (headquarters station) | Every eligible GT ship in your empire |

![Galaxy Trader context menu on a fleet commander](../../../assets/images/galaxy-trader/context-commander.png)

## Workflow

1. Choose one of the actions above. The game refreshes pilot levels, then builds a **Pilot Exchange Plan**.
2. Review **Planned swaps** and **Unchanged** ships (with a short reason when no swap is proposed).
3. Click **Accept** to start. Each ship in a swap pair flies to the **nearest reachable station with a free docking slot** — partners do not need to use the same station.
4. While docking and swapping, ship names show a **[PE]** tag. The tag clears after the exchange finishes.
5. A logbook entry confirms completed swaps.

## Requirements

- **Two selected ships** — Select exactly two of your ships. This works for any pilots, including ships that are not running a Galaxy Trader order. A pilot without a Galaxy Trader record uses the vanilla piloting skill in the plan.
- **Fleet, headquarters, and larger selections** — These still only include ships running a Galaxy Trader order (MK1, MK2, MK3, MK4, Miner) or **Mimic** under a commander with a GT order, with a Galaxy Trader pilot record.
- **Your current ship** — The ship you are flying is never part of an exchange.
- **Not already busy** — Ships already in a pilot exchange (active order or queued) are skipped.

## Swap Rules

- **Cross-class only** — No swaps between two S ships, two M ships, two L ships, or two XL ships.
- **Class minimums** — A swap is only planned if each pilot meets the minimum level for the ship they would receive (S: 1+, M: 3+, L: 6+, XL: 9+). This is not a ship-mod penalty — GT no longer installs slowdown mods on mismatched pilots (since v0.15.17).
- **Fix inversions** — The planner targets cases where a higher-level pilot sits on a smaller ship than a lower-level pilot on a larger one.
- **Fleet commander protection** — A fleet commander will not be assigned a pilot with a lower level than it has now.
- **Training blocked** — Pilots in training or blocked pending training are excluded.

## Plan Overlay — Common Messages

| Message | Meaning |
|---|---|
| Already optimal for this ship class | This pilot already fits that hull size; no swap needed. |
| Fleet commander — will not receive a lower-level pilot | The commander is protected from downgrades. |
| Cross-class swap would cause a pilot performance penalty | The incoming pilot would not meet the minimum level for that ship class; the planner skips the swap. |
| No cross-class partner in selection | Not enough different ship classes in scope to swap. |
| Already queued for pilot exchange | That ship is already part of an exchange in progress. |
| Pilot currently in training / Pilot blocked — training required | Training state prevents this pilot from moving. |
| Pilots already well matched | No beneficial swaps found for this scope. |
| … → no suitable station found | That ship could not find a reachable dock with a free slot. |

## Tips

- Use Pilot Exchange after adding new ships or when you see low-level pilots on L/XL hulls and veterans on S/M hulls.
- **Exchange Pilots (fleet)** is the direct successor to the old fleet-commander redistribute: same goal, but you confirm the plan first.
- Map multi-select is handy for swapping pilots across unrelated fleets without touching the whole empire.
- HQ scope is powerful — review the plan carefully before accepting empire-wide swaps.
- Large ships and station slot limits can delay some pairs; the planner assigns docks independently per ship.

## Promote vs. Pilot Exchange

**Pilot Exchange** swaps captains between ships to match level to hull size. **Promote** moves a subordinate to a different commander — use it when splitting a fleet or making a ship the new commander. Right-click a subordinate → Promote → pick the new commander. See [Fleet Management UI (IN DEV)](../management/fleet-management-ui.md) for the full context menu.
