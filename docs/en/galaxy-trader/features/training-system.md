---
title: "Training System"
lang: en
original_id: 8
translation_id: 46
original_url: "https://crapcode.dev/en/features/training-system.html"
exported: 2026-10-15
---

Certification exams and training stations

## Overview

At levels 3, 6, 9, and 12, pilots must pass a certification exam before they can continue earning XP. This represents real skill development — not just accumulated experience. The exams correspond to rank transitions: Apprentice to Courier, Courier to Supplier, Supplier to Trader, and Trader to Merchant.

Level 15 (Long-Distance Merchant) does not require training. It is reached through experience alone. Once a pilot reaches 6,000 XP, they automatically become a Long-Distance Merchant.

**Vanilla XP only:** When **Use vanilla XP only** is enabled in [Global Settings](../management/global-settings.md), Galaxy Trader does not use the certification gates at levels 3, 6, 9, and 12, and the automatic and manual training flows on this page do not apply — progression is driven by X4’s piloting skill instead. Level-up popups and GT XP awards are also disabled in that mode. Everything below assumes the default GT XP system (that option Off).

## Trading Academy (optional promotion)

Separate from certification: right-click a GT-service ship → **Trading Academy** to pay for on-demand courses to levels 4, 7, or 13. Use **Cancel Training** to abort enrollment or an in-progress run. See the dedicated [Trading Academy](trading-academy.md) article. Academy completion counts like mandatory training for **Autoscale** on ship orders.

## Automatic vs Manual Training

### Automatic Training (Default)

When **Automatic Training** is enabled in Global Settings (the default):

- When a pilot reaches level 3, 6, 9, or 12, the system automatically searches for the **nearest reachable trading station** (not limited by the ship’s trading jump-distance sliders).
- The ship flies there, docks, pays the license fee, and completes the certification exam. No player action is required.
- The system searches for **trading stations only** — it will not send ships to shipyards, wharfs, or equipment docks.

### Manual Training (Send to Training)

When **Automatic Training** is disabled:

- The **Send to Training** button appears in the Fleet Management UI (Control tab). Click it to manually trigger a training run for that ship.
- The system searches for the **nearest reachable trading station** (same as automatic; trading order jump limits do not cap training station search).
- You must remember to send pilots when they hit levels 3, 6, 9, and 12 — they will not gain XP until training completes.

### Manual Docking (Alternative)

You can also train by **manually flying** your ship to a station and docking:

- **Trading stations** — qualify for training.
- **Shipyards, wharfs, and equipment docks** — also qualify once the ship is docked.
- The system will not search for or send ships to shipyards/wharfs/equipment docks, but if you dock there yourself, training will start.

Use this when no trading stations are reachable (e.g. hostile territory, blacklisted sectors) but a shipyard or equipment dock is accessible.

## Training Levels and Costs

| Level | Certification | License Fee | Approximate Duration |
|---|---|---|---|
| 3 | Courier | 5,000 Cr | ~15 minutes |
| 6 | Supplier | 12,000 Cr | ~20 minutes |
| 9 | Trader | 35,000 Cr | ~25 minutes |
| 12 | Merchant | 100,000 Cr | ~30 minutes |

## Valid Training Stations

| Method | Station types searched | Station types accepted when docked |
|---|---|---|
| Automatic / Send to Training | **Trading stations only** | — |
| Manual docking | — | Trading stations, shipyards, wharfs, equipment docks |

Since v0.15.0, training station search picks the **nearest reachable** trading station (blacklists and dock checks still apply). Trading order jump-distance sliders do not limit training travel. If no trading stations are reachable, manually dock at a shipyard, wharf, or equipment dock.

## Training Duration

Training time is calculated as a base time (10 minutes) plus 60 seconds per pilot management skill level. So a Level 12 exam takes roughly 10 plus 12 minutes — about 22 minutes in total.

If training is interrupted (ship undocked, station destroyed), the system automatically finds an alternative station and retries.

## What Happens During Training

1. The pilot reaches a training level (3, 6, 9, or 12).
2. XP gain is paused until training completes.
3. The ship flies to the nearest trading station and docks.
4. The license fee is deducted from your account.
5. The pilot trains for the calculated duration.
6. On completion, the pilot is certified for the next tier.
7. XP gain resumes and the ship returns to trading.

## If You Cannot Afford Training

If your account does not have enough credits for the license fee:

- The pilot's XP remains blocked.
- The ship continues trading but earns no experience.
- You will get a notification explaining the cost and shortfall.
- The system checks again after the next trade.

Budget for training costs, especially the Level 12 exam at 100,000 Cr. Training multiple pilots at once can drain your funds quickly. The notification will tell you exactly how much is needed and how much you have, so you can plan your next move.

## Settings

| Setting | Default | Range | What It Does |
|---|---|---|---|
| Automatic Training | On | On/Off | Ships automatically go to trading stations when training is needed. Off = use "Send to Training" or manual docking. |
| Training Cooldown | 10 minutes | 1–30 min | Minimum time between training sessions |

## Troubleshooting

**Training not starting:** Check that Auto Training is enabled. Verify that a **reachable** trading station exists (the system only searches trading stations, not shipyards). Make sure you have enough credits.

**Pilot stuck at a training level:** The pilot needs to physically dock at a valid training station. The system searches for trading stations only. If no trading stations are reachable (all destroyed, too far, or in hostile territory), training cannot complete. You can manually fly to and dock at a shipyard, wharf, or equipment dock instead — those also qualify.

**Training keeps getting interrupted:** Avoid giving manual orders to ships that are training. Do not reassign orders or move ships mid-exam. Ensure the training station is not destroyed and remains accessible.

**Station destroyed or inaccessible:** The system will search for an alternative station. If none exists within range, training cannot proceed until one becomes available. Check faction relations and sector security if stations exist but remain unreachable.

## Tips

Plan ahead by positioning ships near trading stations before they reach level requirements. Stagger training across your fleet so you always have ships actively trading. Monitor the training status in the ship information panel to avoid manual orders that could interrupt the process.

The license fees add up. A pilot going from level 1 to 15 will pay 5,000 plus 12,000 plus 35,000 plus 100,000 — 152,000 credits total. If you run many traders, consider spacing out their training so you are not hit with several large fees at once.

Training Cooldown prevents a ship from starting another training run too soon after completing one. This mainly matters if a pilot crosses multiple level thresholds in quick succession, which is uncommon. The default of 10 minutes is usually fine.

When a ship is training, it will show a training status in its information panel. Avoid giving it manual orders during this time. If you need the ship for something urgent, cancel the Galaxy Trader order, do your task, then reassign the order. The pilot will attempt training again when the order is active and they reach the next training checkpoint.

Some players prefer to turn off Auto Training and use the "Send to Training" button from the Fleet Management UI when needed. If you do this, you must remember to send them when they hit levels 3, 6, 9, and 12. Until training completes, they will not gain any further XP. For most players, leaving Auto Training on is simpler and more reliable.
