---
title: "Ship Modifications"
lang: en
original_id: 9
translation_id: 42
original_url: "https://crapcode.dev/en/features/ship-modifications.html"
exported: 2026-10-26
---

Automatic Consortium hull and engine bonuses based on pilot level and ship class (since **v0.15.17**).

## Overview

*Since **v0.15.17**: bonus-only Consortium modifications. Performance **penalty** mods for under-skilled pilots on large ships have been **removed**.*

When enabled in **Global Settings → Ship Modifications**, Galaxy Trader automatically installs **Trade Consortium** hull and engine modifications on GT-managed ships. Bonuses depend on **pilot level**, **ship class** (S/M/L/XL), and which **Consortium research** you have completed at your Player Headquarters. There is no manual fitting step.

All GT modifications are system-only (labeled **GT System Only** in the ship UI). Only GT-installed mods are removed when the Galaxy Trader order is cancelled or the feature is turned off.

## How It Works

The system runs in the background. When a pilot levels up, training completes, Consortium research unlocks, or you toggle the global setting, GT reconciles each registered ship and installs, upgrades, or removes its own mods to match the current desired tier.

**Player-installed mods are never touched.** If you fitted your own hull or engine mod in a slot, GT leaves it alone and skips that slot. To use your own mods on a GT-managed ship, cancel the Galaxy Trader default order first — GT then removes only its own modifications and frees the slots.

## Trade Consortium Research (required)

Bonus tiers are gated by a **three-step Consortium research chain** at your PHQ. These are **separate from vanilla ship modification research** in the normal tech tree.

![mod research](../../../assets/images/galaxy-trader/mod-research.png)

| Research (PHQ) | Unlocks | Prerequisite |
|---|---|---|
| **Trade Consortium: Fleet Standard** | Tier 1 hull + engine mods | None (first in chain) |
| **Trade Consortium: Special Specification** | Tier 2 hull + engine mods | Fleet Standard |
| **Trade Consortium: Lost Consortium Ship Technology** | Tier 3 hull + engine mods | Special Specification |

### Research materials (PHQ)

Each project is researched at your **Player Headquarters**. Times below are base research duration before workforce bonuses.

| Research | Time | Materials required |
|---|---|---|
| **Fleet Standard** | 10 min | Nividium 100, Advanced Electronics 500, Energy Cells 625, Field Coils 250, Superfluid Coolant 400 |
| **Special Specification** | 15 min | Nividium 400, Advanced Electronics 2,000, Energy Cells 2,500, Field Coils 1,000, Superfluid Coolant 1,600 |
| **Lost Consortium Ship Technology** | 20 min | Nividium 1,600, Advanced Electronics 8,000, Energy Cells 10,000, Field Coils 4,000, Superfluid Coolant 6,400 |

Special Specification requires **Fleet Standard** completed; Lost Technology requires **Special Specification** completed (in addition to the material costs above).

If a pilot qualifies for a higher tier but you have not finished that research yet, GT installs the **highest tier your research allows** (for example a level-15 XL pilot with only Fleet Standard researched keeps Tier 1 until you complete the later projects). When research completes, eligible ships refresh automatically.

## When Bonuses Apply (pilot level + ship class)

Thresholds differ by hull size. Below the Tier 1 level for that class, **no GT bonus mod** is installed (stock ship performance — no penalty).

| Ship class | Tier 1 (Fleet Standard) | Tier 2 (Special Specification) | Tier 3 (Lost Technology) |
|---|---|---|---|
| **S** | Level 2+ | Level 4+ | Level 7+ |
| **M** | Level 4+ | Level 7+ | Level 10+ |
| **L** | Level 7+ | Level 10+ | Level 13+ |
| **XL** | Level 10+ | Level 13+ | Level 15 |

## Bonus Effects (per tier)

Each tier installs one hull mod and one engine mod. Hull mods reduce mass and improve radar range. Engine mods improve forward thrust, rotation, and strafe; higher tiers also add boost thrust (tier 1 has no boost bonus). Values are fixed — not random rolls.

| Tier | Hull (mass / radar) | Engine (forward / boost / rotation / strafe) |
|---|---|---|
| **1 — Fleet Standard** | -10% / +20% | +10% / — / +20% / +10% |
| **2 — Special Specification** | -15% / +20% | +20% / +5% to +25% / +50% / +25% |
| **3 — Lost Technology** | -20% / +20% | +30% / +10% to +50% / +120% / +60% |

## Installing Your Own Mods on a GT-Managed Ship

While a Galaxy Trader order is active and GT holds a modification slot, you cannot swap that slot manually.

1. **Remove or replace the ship's Galaxy Trader default order.** GT uninstalls **only its own** Consortium mods and frees those slots.
2. **Fit your mods at a shipyard** (or the normal fitting menu) in the slots GT just cleared.
3. **Re-assign Galaxy Trader later** if you want Consortium bonuses on any *remaining empty* slots — with **Ship Modifications** still enabled in Global Settings.

**Your player-installed mods are never overwritten.** When GT runs again, it installs or upgrades Consortium mods only in slots it controls. If you already fitted your own hull or engine mod in a slot, GT **skips that slot** and leaves your mod in place. You can mix player mods and GT Consortium mods on the same ship (for example your engine mod in one slot and GT hull bonus in the other, when both slots exist).

## Tips

- Research the Consortium chain early if you rely on the feature — pilot level alone is not enough for Tier 2/3.
- Larger ships need higher pilot levels before any bonus appears; a level-5 pilot on an XL freighter simply runs without GT mods (no slowdown penalty).
- Use [Pilot Exchange](pilot-exchange.md) to put your highest-level pilots on your largest hulls so they qualify for higher bonus tiers sooner.
- Check active mods in the ship equipment list or use **GT Diagnose** for desired tier, research gates, and install state.
