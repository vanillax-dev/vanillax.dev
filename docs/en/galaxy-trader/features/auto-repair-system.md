---
title: "Auto-Repair System"
lang: en
original_id: 14
translation_id: 51
original_url: "https://crapcode.dev/en/features/auto-repair-system.html"
exported: 2026-10-15
---

Automatic hull repair

## Overview

Pilots at Level 12 or higher can automatically send their ships for repairs when hull damage exceeds a configurable threshold. Instead of waiting for you to notice the damage, the ship takes care of itself.

## How It Works

After completing a trade, the system checks the ship's hull integrity. If it is below the threshold (default 95%), the ship automatically:

1. Finds the nearest repair-capable station (shipyard, wharf, or equipment dock). Player-owned stations are preferred when available.
2. Flies to the station and docks
3. Gets repaired (credits deducted from your account)
4. Returns to trading once repairs are complete

The ship's name updates to show the repair status if Ship Naming is enabled.

## Requirements

- **Pilot Level 12 or higher** — auto-repair is not available to lower-level pilots
- **Auto-Repair enabled** in Global Settings (on by default)
- **A reachable repair station** within the ship's travel range
- **Sufficient credits** to pay for repairs

## Settings

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Enable Auto-Repair | On | On/Off | Master toggle for automatic repairs |
| Hull Repair Threshold | 95% | 50–99% | Hull percentage that triggers repair |

The minimum pilot level for this feature is fixed at 12.

## When Repair Triggers

Repair checks happen after each trade completion. The ship will not interrupt a trade in progress to go repair — it finishes the current run first, then checks hull status.

If the ship takes damage during travel (hostile encounter, collision), it continues to the trade destination, completes the trade, and then evaluates whether repair is needed.

## Interaction with Other Systems

- **Defensive Equipment:** Level 15 pilots restock countermeasures and repair drones, which can reduce the frequency of hull damage
- **Threat Intelligence:** When active, threat avoidance helps ships avoid combat situations entirely
- **Ship Naming:** Repair status appears in the ship name as a state abbreviation (default: RP)

## Tips

- At 95% threshold, ships repair even minor scratches. This keeps them in top condition but means more repair trips. Lower the threshold to 80 or 85% if you want ships to keep trading through minor damage.
- Repair costs come from your main account, just like training fees. Keep this in mind when budgeting.
- If a ship cannot find a repair station, it continues trading until one becomes available.
