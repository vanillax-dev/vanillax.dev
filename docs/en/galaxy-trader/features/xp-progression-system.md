---
title: "XP Progression System"
lang: en
original_id: 7
translation_id: 43
original_url: "https://crapcode.dev/en/features/xp-progression-system.html"
exported: 2026-11-24
---

How pilots earn XP and unlock abilities

## How Pilots Gain Experience

Pilots earn XP from successful trades. The amount depends on the trade's profitability: bigger profits mean more XP. The XP Multiplier in Global Settings (50 to 200 percent) lets you speed up or slow down progression.

A Commander Bonus setting awards a percentage of subordinate XP to the commander pilot. The default is 10 percent.

A different mod can give this XP to its own pilots. See the [XP API](../api/xp-api.md).

## Vanilla XP only

If **Use vanilla XP only** is turned on in [Global Settings](../management/global-settings.md), pilots no longer follow this 15-level Galaxy Trader track. Trader and miner orders then use the game’s normal **piloting** skill (jump range and related limits follow vanilla rules). Trade-based GT XP, the level table below, and GT rank titles do not apply. Certification and auto-training described in the [Training System](training-system.md) are for the default GT XP path only.

## Levels and Ranks

Galaxy Trader uses a 15-level management skill system. As pilots level up, they unlock new abilities and earn rank titles. This system is separate from the base game's pilot skill stars. Galaxy Trader tracks its own management skill internally.

**Jump range:** In GT XP mode, each level caps how far order distance sliders can go (max buy/sell, coverage, gather/sell, and similar). Your slider cannot exceed the pilot's tier maximum; **Autoscale** on an order snaps distances to that cap after mandatory training or [Trading Academy](trading-academy.md) completion.

| Level | Rank | XP Required | Max Jump Range | Training Required | Key Unlocks |
|---|---|---|---|---|---|
| 1 | Apprentice | 0 | 1 jump | — | Basic trading |
| 2 | Apprentice | 100 | 1 jump | — | — |
| 3 | Courier | 250 | 3 jumps | Yes | Extended range |
| 4 | Courier | 450 | 3 jumps | — | — |
| 5 | Courier | 700 | 3 jumps | — | — |
| 6 | Supplier | 1,000 | 5 jumps | Yes | Threat detection |
| 7 | Supplier | 1,350 | 5 jumps | — | — |
| 8 | Supplier | 1,750 | 5 jumps | — | — |
| 9 | Trader | 2,200 | 10 jumps | Yes | Gravidar intelligence |
| 10 | Trader | 2,700 | 10 jumps | — | — |
| 11 | Trader | 3,250 | 10 jumps | — | — |
| 12 | Merchant | 3,850 | 15 jumps | Yes | Auto-repair |
| 13 | Merchant | 4,500 | 15 jumps | — | — |
| 14 | Merchant | 5,200 | 25 jumps | — | — |
| 15 | Long-Distance Merchant | 6,000 | 25 jumps | — | Defensive equipment, max range |

## What Each Level Unlocks

**Levels 1–2 (Apprentice):** Basic trading within **1 jump**. The pilot is learning the ropes.

**Levels 3–5 (Courier):** After passing the first certification exam, jump range rises to **3 jumps**. They can reach more stations and find better deals.

**Levels 6–8 (Supplier):** Range increases to **5 jumps**. Threat detection activates. The pilot begins avoiding hostile sectors and dangerous routes.

**Levels 9–11 (Trader):** Range increases to **10 jumps**. Gravidar intelligence unlocks. The pilot can discover stations they haven't visited via gravidar scan; the mod updates the trade subscription for newly detected stations so trade offers become available. This broadens market knowledge without requiring manual contact.

**Levels 12–14 (Merchant):** Range rises to **15 jumps** at level 12, then **25 jumps** at level 14. Auto-repair becomes available at level 12. The pilot automatically sends the ship for repairs when hull damage exceeds the threshold. Fleet coordination and threat reporting are enhanced.

**Level 15 (Long-Distance Merchant):** Maximum jump range (**25 jumps**) and automatic defensive equipment restocking. This is the final rank.

## Training Requirements

At levels 3, 6, 9, and 12, pilots must complete a certification exam before continuing to gain XP. If Auto Training is enabled (the default), ships automatically fly to the nearest trading station and take the exam. With Auto Training off, use "Send to Training" from the Fleet Management UI, or manually dock at a qualifying station (trading station, shipyard, wharf, or equipment dock). See the [Training System](training-system.md) for automatic vs manual training.

Level 15 does not require training. Pilots reach the final rank through experience alone. The progression from Apprentice to Long-Distance Merchant is meant to feel like real career growth: experience builds first, then certification opens the next tier of capabilities.

## Settings

These settings are in Global Settings, under XP and Training:

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Automatic Training | On | On/Off | Ships automatically go for training when needed |
| XP Multiplier | 100% | 50–200% | How fast pilots gain XP |
| Commander Bonus Percent | 10% | 0–50% | Percentage of subordinate XP awarded to commanders |

## Tips

At 100 percent XP Multiplier, expect roughly 500 trades to reach Level 15. Start pilots in busy sectors with lots of stations — more trade opportunities mean faster leveling.

The ship name shows rank, level, and XP if Ship Naming is enabled in Global Settings.

Higher-value wares tend to yield more XP per trade, but any completed trade contributes. Long-distance trades can be more profitable and thus more rewarding in XP. Running multiple traders in parallel lets your fleet level up faster overall.

If you want faster progression, bump the XP Multiplier above 100 percent. If you prefer a more gradual climb, lower it. The Commander Bonus is useful when you run subordinate traders under a single commander ship — the commander gains a share of their XP and levels up alongside them.

## Troubleshooting

**No XP gains:** Check that XP Progression is enabled in global settings. Confirm ships are actually completing trades. Ensure no other mods are interfering.

**Stuck at a training level:** The pilot needs to physically dock at a qualifying station. The system searches for trading stations only; if none are reachable, manually fly to and dock at a shipyard, wharf, or equipment dock — those also qualify. Verify you have enough credits for the license fee. See [Training System](training-system.md).

**Slow progression:** Increase the XP Multiplier in global settings. Focus on higher-value trades. Use multiple concurrent traders to speed up fleet-wide leveling.

**Rank titles or levels look wrong:** Galaxy Trader uses its own management skill levels (1–15) and rank titles. These are separate from the base game's pilot stars. Apprentice covers levels 1–2, Courier 3–5, Supplier 6–8, Trader 9–11, Merchant 12–14, and Long-Distance Merchant is level 15 only.

**Commander Bonus not working:** The Commander Bonus only applies when a ship is a subordinate under a commander. Standalone Galaxy Trader ships do not have a commander to receive the bonus. Check that your fleet structure uses the correct command hierarchy.

## Summary

Pilots gain XP from profitable trades and progress through 15 levels. Ranks advance from Apprentice to Long-Distance Merchant. Training is required at levels 3, 6, 9, and 12. Level 15 is experience-only. The XP Multiplier and Commander Bonus let you tailor progression to your play style. Start pilots in busy sectors, spread your fleet, and let the system handle the rest.
