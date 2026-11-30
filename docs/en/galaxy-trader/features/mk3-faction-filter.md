---
title: "MK3 Faction Filter"
lang: en
original_id: 6
translation_id: 31
original_url: "https://crapcode.dev/en/features/mk3-faction-filter.html"
exported: 2026-10-15
---

Block trading with specific factions

The **MK3 Faction Filter** lets fleet commanders block trading with specific factions. Ships and their subordinates will not buy from or sell to stations owned by blocked factions.

The list is created dynamicly and works also for modded factions like SWI

## Who Can Use It?

Only **MK3 fleet commanders** — ships that have the Galaxy Trader MK3 order *and* have subordinates assigned to them. Solo MK3 traders do not have access to the faction filter.

## How to Open

![context commander](../../../assets/images/galaxy-trader/context-commander.png)

1. Right-click the **commander ship** (the one with subordinates).
2. Open **Galaxy Trader** in the context menu.
3. Select **MK3 Faction Blacklist**.

![faction blacklist](../../../assets/images/galaxy-trader/faction-blacklist-placeholder.svg)

You can also open it from the [Fleet Management UI (IN DEV)](../management/fleet-management-ui.md) — right-click a commander in the fleet panel and choose the same option.

## What It Does

- **Blocks trades** — The commander and all its subordinates will not buy from or sell to stations owned by factions on the blacklist.
- **Per-fleet control** — Each commander can have its own blacklist. Different fleets can avoid different factions.
- **Use cases:**
- Avoid trading with factions you're at war with
- Refuse to support factions you dislike
- Keep traders out of hostile territory when combined with threat avoidance
- Isolate a fleet to trade only with allies

## Inheritance

Subordinates **inherit** the commander's faction blacklist. When you add or remove a faction on the commander, the change applies to the whole fleet immediately. You do not configure the blacklist on each subordinate.

## Ship Naming

Ships affected by a custom faction blacklist can display a prefix (e.g. **CB** for "Custom Blacklist") in their name. This helps you see at a glance which fleets have restrictions.

Configure the prefix in [Global Settings](../management/global-settings.md) → Ship Naming → **Custom Blacklist Tag**. The default is "CB".
